# Local Patches (Cryptoom fork of chigwell/telegram-mcp)

Liste der lokalen Abweichungen gegenüber `upstream/main`. Bei jedem Upstream-Merge
(`git fetch upstream && git merge upstream/main`) prüfen, ob die Patches noch
greifen, und sie sonst neu anwenden.

## Patch 1: Server-CLI-Roots mit Client-MCP-Roots unionen (2026-06-05)

**Datei:** `telegram_mcp/runtime.py`, Funktion `_get_effective_allowed_roots_with_status`.

**Problem:** Der MCP-Server fragt den Client (z.B. Claude Code) nach dessen MCP-Roots.
Sobald der Client welche meldet (Claude Code meldet das aktuelle Projekt-cwd),
**ersetzte** der Upstream-Code die per CLI übergebenen `SERVER_ALLOWED_ROOTS` komplett
(`if client_roots: return client_roots`). Dadurch war ein explizit per CLI gesetzter
Outbox-Root (`uv run main.py /Users/.../.local/share/telegram-mcp/outbox`) faktisch
wirkungslos: `send_file`/`send_voice` aus der Outbox lieferten
`Path is outside allowed roots.`, weil nur das Client-cwd erlaubt war.

**Fix:** Die Server-CLI-Roots werden mit den Client-Roots **unioniert** statt ersetzt:
```python
return _dedupe_paths(client_roots + fallback_roots), ROOTS_STATUS_READY
```
Dadurch bleibt die operator-konfigurierte Outbox projektübergreifend nutzbar, während
das Client-cwd ebenfalls erlaubt bleibt. Der explizite Client-Deny-all-Pfad (leere
Roots-Liste) bleibt **unangetastet** und wird weiter respektiert (Security-Signal).

**Begründung / Security:** Der Union fügt nur die Pfade hinzu, die der Operator selbst
explizit per CLI gesetzt hat (ein kontrollierter, leerer Staging-Ordner). Das ist exakt
der Zweck des CLI-Args. Das Upstream-Verhalten "Client gewinnt" ist konservativer
(Least-Privilege), widerspricht aber der expliziten Operator-Absicht beim Setzen eines
CLI-Roots.

**Test:** `tests/test_file_path_security.py::test_client_roots_union_server_allowlist`
(ersetzt den früheren `test_client_roots_replace_server_allowlist`, der das alte
Replace-Verhalten festschrieb). Erwartet jetzt
`roots == [client_root, server_root]` und dass beide Roots auflösen.

**Wirksam nach:** MCP-Server-Neustart (Claude Code neu starten), damit `runtime.py`
neu geladen wird.

## Patch 2: get_participants/get_full_chat gegen Telethon-Drift gehärtet (2026-08-19)

**Dateien:** `telegram_mcp/tools/groups.py` (`get_participants`), `telegram_mcp/tools/chats.py`
(`get_full_chat`).

**Problem 1 (get_participants):** `get_participants` rief
`cl.iter_participants(chat_id, limit=page_size, offset=offset)` auf. Die installierte
Telethon-Version (1.42.0) kennt kein `offset`-Kwarg mehr an `iter_participants`
(`ChatMethods.iter_participants()` nimmt nur `entity`, `limit`, `search`, `filter`, ...).
Jeder Aufruf mit `page > 0` scheiterte mit
`TypeError: ChatMethods.iter_participants() got an unexpected keyword argument 'offset'`
(Code GEN-ERR-793, live getroffen am 2026-08-19 gegen die Supergroup -1003957110353).

**Fix 1:** Pagination läuft jetzt über `limit` allein, mit lokalem Slicing:
```python
async for participant in cl.iter_participants(chat_id, limit=offset + page_size):
    participants.append(participant)
participants = participants[offset:]
```
Für kleine bis mittlere Gruppen (der Use-Case dieses Tools) ist das akzeptabel. Für sehr
große Channels wäre ein Aufruf von `functions.channels.GetParticipantsRequest` mit echtem
`offset`-Feld effizienter, aber `iter_participants` bleibt die einfachere, von Telethon
gewartete API-Oberfläche. Weil der Fetch jetzt O(offset + page_size) statt O(page_size)
kostet, ist zusätzlich eine harte Obergrenze eingezogen: `offset + page_size` darf 10000
nicht überschreiten, sonst liefert das Tool einen klaren Fehler statt unbegrenzt Teilnehmer
in den Speicher zu ziehen.

**Problem 2 (get_full_chat):** `get_full_chat` fehlte der `@validate_id("chat_id")`-Decorator,
den alle anderen chat_id-Tools in derselben Datei tragen (siehe `leave_chat`,
`get_participants`). Ohne Validierung/Normalisierung landete ein rohes `chat_id` direkt in
`resolve_entity()`, das bei einer Supergroup-ID ohne warmen Dialog-Cache mit
`ValueError: Could not resolve entity for '-1003957110353', including marked variants []`
scheiterte (Code CHAT-ERR-448, live getroffen am 2026-08-19).

**Fix 2:** `@validate_id("chat_id")` ergänzt, konsistent mit den anderen Tools in
`chats.py`/`groups.py`. Der Decorator normalisiert String-IDs zu int und validiert den
Wertebereich, ändert an `resolve_entity()` selbst nichts. Die eigentliche
Cache-Warming-/Marked-ID-Fallback-Logik in `resolve_entity()` (siehe
`telegram_mcp/runtime.py`) war bereits korrekt und bleibt unangetastet; ob CHAT-ERR-448
allein durch die fehlende Normalisierung ausgelöst wurde oder ob die betroffene Supergroup
zum Fehlerzeitpunkt zusätzlich noch keinen warmen Dialog-Cache hatte, ist mit den
vorliegenden Log-Daten nicht abschließend zu trennen. Die Live-Verifikation nach einem
regulären Neustart des MCP-Servers zeigt, ob damit beide Tools zuverlässig laufen.

**Test:** `tests/test_participants_pagination.py`. Mockt `iter_participants` exakt mit der
Telethon-1.42-Signatur (kein `offset`-Kwarg, sonst TypeError wie im echten Fehlerfall) und
prüft Pagination über mehrere Seiten inkl. Grenzfällen (letzte Teilseite, Seite jenseits
des Endes). Ein zusätzlicher Guard-Test importiert die echte installierte Telethon-Version
und stellt sicher, dass `offset` dort tatsächlich fehlt, damit der Fix nicht an einer
zukünftigen Telethon-Version vorbeizielt. Läuft komplett offline, kein Telegram-Client,
keine Session.

**Wirksam nach:** MCP-Server-Neustart (Claude Code neu starten), damit `groups.py`/`chats.py`
neu geladen werden. NICHT in dieser Session/diesem Chip getestet, siehe Completion-Report.

## Stand nach Merge 2026-09-16 (TG-01, `upstream/main` 30e4ba8, 138 Commits nachgezogen)

**Patch 1 (Server-CLI-Roots-Union): aktiv, neu integriert in eine gewachsene Zielfunktion.**
Upstream hat `_get_effective_allowed_roots_with_status` seit dem letzten Sync stark
umgebaut: Timeout-Handling fuer `roots/list` (`TELEGRAM_ROOTS_TIMEOUT_SECONDS`), ein neuer,
standardmaessig AUS-geschalteter Fallback-Mechanismus `TELEGRAM_ALLOW_SERVER_ROOTS_FALLBACK`
fuer den Fall, dass der Client eine LEERE Roots-Liste meldet oder `list_roots` unerwartet
fehlschlaegt, plus mehrere neue `ROOTS_STATUS_*`-Werte. Dieser neue Fallback deckt NUR den
leeren/fehlerhaften Fall ab, nicht unseren Fall (Client meldet nicht-leere Roots, z.B. das
Projekt-cwd von Claude Code, aber ohne den Outbox-Pfad). Der Merge hat unseren Union-Patch im
`if client_roots:`-Zweig unkonfliktiert uebernommen (git hat ihn als reine, additive Aenderung
gegenueber der Basis erkannt), die eigentliche Konflikt-Stelle lag nur bei der leeren-Liste-
Behandlung direkt darunter. Dort wurde die Upstream-Loesung (opt-in Fallback) uebernommen,
unser alter Kommentar ("wir fallen hier bewusst NICHT zurueck") ist damit ueberholt und wurde
durch Upstreams Kommentar ersetzt, der den neuen opt-in-Mechanismus korrekt beschreibt. Fund
in `telegram_mcp/runtime.py`, Zeile ca. 1890-1913 nach dem Merge.

**Patch 2 Fix 1 (`get_participants`-Pagination): upstream-merged, unsere 10000er-
Sicherheitsgrenze bleibt bewusst aktiv (Olli-Entscheidung 2026-09-16).** Upstream hat exakt
dasselbe Fix-Pattern (`limit=offset+page_size` plus lokales Slicing) selbststaendig
eingefuehrt, ohne unsere zusaetzliche Obergrenze `offset + page_size <= 10000`. Da unser Guard
textuell VOR der eigentlichen Konflikt-Stelle lag (ausserhalb des Merge-Konflikts, rein
additiv gegenueber der gemeinsamen Basis), hat der Merge ihn unveraendert beibehalten. Das war
zunaechst KEIN bewusster Entscheid dieses Chips, sondern ein Nebenprodukt der Merge-Mechanik,
die Frage ging darum als offener Punkt in den Completion-Report. Olli hat sie am 2026-09-16
explizit entschieden: Grenze bleibt, reiner Memory-Schutz ohne Funktionsverlust im Normalfall
(Nikolas-Gruppen sind keine Mega-Channels). `tests/test_participants_pagination.py` (inkl. Guard-Test
gegen die real installierte Telethon-Signatur) bleibt vollstaendig gruen, unveraendert
uebernommen, kein Anpassungsbedarf.

**Patch 2 Fix 2 (`@validate_id("chat_id")` auf `get_full_chat`): aktiv, unveraendert
uebernommen.** `chats.py` hat beim Merge KEINEN Konflikt ausgeloest (Upstream hat diese
konkrete Zeile nicht angefasst), der Decorator steht unveraendert auf Zeile 733.

**`telethon>=1.45.0`:** `uv sync` erfolgreich, `telethon==1.45.0` installiert (MTProto Layer
229 laut Upstream-Commit `0f6253c`). Volle Testsuite (628 Tests) laeuft gruen gegen die neue
Version, keine weiteren Signatur-Drifts jenseits der beiden bekannten Patches gefunden.

**Neue Upstream-Faehigkeiten, fuer unsere Nutzung potenziell relevant** (volle Liste im
Completion-Report `00-Index/inbox/spawn-2026-09-16-tg-01-fork-update.md`): natives
Voice/Video-Note-Transkript-Tool (`TELEGRAM_TRANSCRIBE`, Groq- oder Telegram-Premium-Engine),
Session-Pool fuer mehrere gleichzeitige Clients auf demselben Account
(`TELEGRAM_SESSION_STRINGS`), Session-Lock (`TELEGRAM_SESSION_LOCK=exclusive|shared`),
opt-in Server-Roots-Fallback (`TELEGRAM_ALLOW_SERVER_ROOTS_FALLBACK`, siehe Patch 1 oben),
Roots-Timeout (`TELEGRAM_ROOTS_TIMEOUT_SECONDS`), Tool-Exposure-Allowlist im Read-Only-Modus
(`TELEGRAM_EXPOSED_TOOLS=read-only+send_message,...`), Forum-Topic-Tools, Reply-Quotes in
Message-Reads, `remove_user`-Tool fuer Gruppen (Eject ohne Bann), konfigurierbare
Geraete-Identitaet, HTTP/SSE-Transport.

## Upstream-Merge 2026-09-21 (12 Commits, Merge-Commit `57aa52f`)

Neue Upstream-Features/-Fixes: Bot-Identity-Dialogs-Fallback (#232), Forward-Result-IDs (#230),
Groq-OGA-Audio-Transkription-Fix (#229), Windows-Install-Guard-Fix (#228), konfigurierbare
Per-Tool-Extension-Allowlists via `TELEGRAM_FILE_EXTENSIONS` (#227), Context-Link-URLs (#225).

Merge lief ohne Konflikte (`git merge upstream/main --no-edit`), Auto-Merge traf genau die 3
patch-tragenden Dateien (`runtime.py`, `chats.py`, `groups.py`). Beide lokalen Patches nach dem
Merge per grep verifiziert, unveraendert vorhanden:
- Patch 1 (`_dedupe_paths(client_roots + fallback_roots)`): `runtime.py:2019`
- Patch 2a (`iter_participants(chat_id, limit=offset + page_size)`): `groups.py:287`
- Patch 2b (`@validate_id("chat_id")` vor `get_full_chat`): `chats.py:740`

Volle Testsuite (`test_runtime.py`, `test_forward_message_routing.py`,
`test_bot_dialogs_fallback.py`, `test_transcription.py`): 187 passed.

## Upstream-Uebernahmen (2026-10-19, Branch claude/tg-t1-t2-20261019)

- T1: `delete_message` und `delete_messages_bulk` loeschen nur IDs, die zum angegebenen Chat gehoeren (Upstream chigwell/telegram-mcp 11aa6d6, sinngemaess; zusaetzlich Guard fuer leere ID-Liste). Test: `tests/test_delete_chat_scope.py`.
- T2: Timeout-Fehlertext sagt "Completion is unknown" (Upstream 5ec67f8). SessionLock-Datei nur nach Session benannt (`session-<digest>.lock`, Upstream 0485958). Folge: Prozesse mit altem Lockpfad (`<label>-<digest>.lock`) und neue Prozesse sehen sich beim Uebergang nicht, daher beim Rollout alte Prozesse vollstaendig beenden, bevor neue starten.
- Rollout-Pruefung (Review R1 P2-3): Zwei Labels mit derselben Session im selben Prozess fuehren im exklusiven Lockmodus nach 20 s Grace (`SessionLockError`, Exit 1 des ganzen Servers) zum Abbruch. Vor dem Rollout durch den Owner ohne Offenlegung von Secrets pruefen, dass keine Konfiguration zwei Labels mit derselben Session nutzt (Sessions nur vergleichen, nicht ausgeben). Alte `<label>-<digest>.lock`-Dateien nicht loeschen, solange ein alter Prozess laeuft.
- Fix-Runde R1: `_ids_outside_chat` dedupliziert die IDs und bricht bei kuerzerer/laengerer Telethon-Antwort ohne Loeschung ab (P2-1, P3-1). Produzententests mit echtem Telethon-Client: `tests/test_delete_chat_scope_telethon.py` (P2-2). Grenze: der Fake-Server bildet Telegram nach, kein Livebeweis.

## Upstream-Merge 2026-11-28

- Basis des Forks: `62fed5484d1c56ec4df41fbcbd8d827e9268d689`. Übernommener Upstream-Stand: `cb7ab43f579dc8b87cc6324e0617cd5d31cba8a9` (355 Commits).
- Fünf Konfliktdateien: Session-Sperre und Chat-ID-Decorator aus Upstream, Fork-Test für den gemeinsamen Sperrpfad je Session bleibt erhalten. Streaming-Pagination mit Upstream-Lookahead und Fork-Grenze von 10.000 Teilnehmern, auch für die letzte erlaubte Seite. Löschschutz für leere ID-Listen und unvollständige Antworten bleibt erhalten, ergänzt um das Upstream-Audit.
- Der Fork verknüpft erfolgreich gelesene Client-Roots weiterhin mit der ausdrücklich konfigurierten Server-Outbox. Der neu hinzugekommene Upstream-Test für das ersetzende Standardverhalten wurde auf diesen bestehenden Fork-Vertrag angepasst. Die neuen Tests für `TELEGRAM_SERVER_ROOTS_ONLY` bleiben erhalten.
- Volle Suite in separater Umgebung aus `uv.lock` auf dem M4: 2.255 bestanden, 93,66 % Coverage laut bestehender Konfiguration, ein Starlette-Hinweis. Python 3.13.18, MCP 1.30.0, pypdf 6.21.4. Das Sicherungsverfahren für Telegram-Sessions ist vor einer späteren Produktivumstellung separat zu prüfen.
