# Code signing policy

Free code signing provided by [SignPath.io](https://about.signpath.io/), certificate by [SignPath Foundation](https://signpath.org/).

> Jump to the German version: [Richtlinie zur Code-Signatur](#richtlinie-zur-code-signatur-deutsch)

## What is signed

Only `DarkMountDeck.exe` from the [releases](https://github.com/Moepchi/dark-mount-deck/releases) of this repository.
It is built by GitHub Actions ([`release.yml`](https://github.com/Moepchi/dark-mount-deck/blob/main/.github/workflows/release.yml))
directly from the tagged commit of the public source code – never on a private machine. Third-party files such as
Stream Deck plugins are not part of the release and are never signed by this project.

## Team roles

| Role | Who |
|---|---|
| Committers and reviewers | [Moepchi](https://github.com/Moepchi) |
| Approvers (each signing request) | [Moepchi](https://github.com/Moepchi) |

Changes from outside contributors arrive as pull requests and are reviewed by the maintainer before they are merged.
This also applies to AI-assisted changes. All team members use multi-factor authentication for GitHub and SignPath.

## Privacy policy

This program will not transfer any information to other networked systems unless specifically requested by the user
or the person installing or operating it. In detail:

- **Update check** – off by default. Only if you tick *Check for updates*, Deck asks the public GitHub API once per
  start for the latest release number. Nothing about you or your keyboard is sent.
- **Actions you set up yourself** – opening a website, running a command, or Stream Deck plugins you install – connect
  wherever *you* point them. Plugins are third-party software with their own privacy rules.
- **No telemetry**, no account, no analytics. Key presses are never logged or sent anywhere.

---

<a name="richtlinie-zur-code-signatur-deutsch"></a>
# Richtlinie zur Code-Signatur (deutsch)

Kostenlose Code-Signatur durch [SignPath.io](https://about.signpath.io/), Zertifikat von der [SignPath Foundation](https://signpath.org/).

## Was signiert wird

Nur `DarkMountDeck.exe` aus den [Releases](https://github.com/Moepchi/dark-mount-deck/releases) dieses Repositorys.
Sie wird von GitHub Actions ([`release.yml`](https://github.com/Moepchi/dark-mount-deck/blob/main/.github/workflows/release.yml))
direkt aus dem getaggten Commit des öffentlichen Quellcodes gebaut – nie auf einem privaten Rechner. Fremde Dateien wie
Stream-Deck-Plugins gehören nicht zum Release und werden von diesem Projekt nie signiert.

## Rollen

| Rolle | Wer |
|---|---|
| Committer und Prüfer | [Moepchi](https://github.com/Moepchi) |
| Freigabe (jede Signatur) | [Moepchi](https://github.com/Moepchi) |

Änderungen von außen kommen als Pull Request und werden vor dem Zusammenführen vom Maintainer geprüft. Das gilt auch
für Änderungen, die mit KI-Unterstützung entstanden sind. Alle Beteiligten nutzen Zwei-Faktor-Anmeldung für GitHub
und SignPath.

## Datenschutz

Dieses Programm überträgt keine Informationen an andere Systeme im Netz, außer der Nutzer oder die Person, die es
installiert oder betreibt, verlangt das ausdrücklich. Im Einzelnen:

- **Update-Prüfung** – standardmäßig aus. Nur wenn du *Nach Updates suchen* anhakst, fragt Deck einmal pro Start die
  öffentliche GitHub-API nach der neuesten Versionsnummer. Dabei wird nichts über dich oder deine Tastatur gesendet.
- **Aktionen, die du selbst einrichtest** – Website öffnen, Befehl ausführen oder Stream-Deck-Plugins, die du
  installierst – verbinden sich dorthin, wohin *du* sie schickst. Plugins sind Fremdsoftware mit eigenen Regeln.
- **Keine Telemetrie**, kein Konto, keine Analyse. Tastendrücke werden nie protokolliert oder irgendwohin gesendet.
