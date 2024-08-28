# Anwendung bauen

- [Maven Release in GitHub erstellen](https://github.com/qcastel/github-actions-maven-release)
- [Release in GitHub als Workflow erstellen](https://github.com/marvinpinto/action-automatic-releases)

Wir können lokal auf macOS eine Version mit einem lauffähigen .dmg Image erstellen.

Ich habe auf GitHub ein schönes [Beispielprojekt](https://github.com/wiverson/maven-jpackage-template) für das Bauen von Java-Anwendungen gefunden.

## macOS

### Image aus dem Internet laden

Wenn man auf macOS ein .dmg aus dem Internet lädt, kann man es nicht ausführen;
Auch keine App innerhalb des .dmg-Files.

Wenn man die App in ein Verzeichnis kopiert, kann man die Attribute im Terminal anschauen.

```sh
$ xattr Empire.app
```

Das Attribut com.apple.quaratine kann man löschen und danach kann man die App öffnen.

```sh
$ sudo xattr -r -d com.apple.quarantine Empire.app
$ open Empire.app
```

Dies birgt natürlich ein **Sicherheitsrisiko** in sich!!!
