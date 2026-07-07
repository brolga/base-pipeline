# teuto.net Base Pipeline

Die **teuto.net Base Pipeline** wurde entwickelt, um die folgenden Ziele zu erreichen:

- gemeinsame **Versionierung** der Plattform und ihrer Dokumentation in einem **Git-Monorepo**  
- automatisierte und auditierbare **Entwicklungs- und Deploymentprozesse**  
- integrierte **Tests** und **Qualitätssicherung**  
- zentrales **Monitoring** relevanter Betriebsparameter  
- **lokale Deploybarkeit** auf dem Laptop eines Entwicklers  
- **Modularisierbarkeit** der Komponenten mittels **Helm-Paketen**  
- vollständig **automatisierter Release-Prozess**  
- automatisches Einspielen von Updates mittels **Renovate Bot**

## Updates und Releases

Die Pipeline ist so konzipiert, dass alle **Backend- und Frontend-Services** der Applikationsplattform gemeinsam in einem **Git-Monorepo** verwaltet werden können.  
Dies **ermöglicht es**, sämtliche Services zentral zu **versionieren**, zu **testen** und zu **deployen**.

Die vollständige Konfiguration der Plattform – einschließlich Container- und Helmdefinitionen – kann im Git versioniert und über automatisierte Deployment-Pipelines in GitLab ausgerollt werden.  

Neue Plattformfunktionen können in **Feature-Branches** entwickelt und getestet werden.  
Für jede Entwicklung kann automatisiert eine eigene, isolierte Plattforminstanz gestartet werden, was es **ermöglicht**, mehrere Feature-Umgebungen **parallel** und **unabhängig** voneinander zu betreiben.  

Ende-zu-Ende-Tests können direkt in die Pipeline integriert werden.  
Durch das **Vier-Augen-Prinzip** im Merge-Request-Review können Änderungen geprüft werden, bevor sie in den **Staging-Branch** übernommen werden.

### Automatisierte Updates durch den Renovate Bot

Feature-Branches können auch dazu **genutzt werden**, Software-Updates durch den **Renovate Bot** zu automatisieren.  
Der Bot prüft regelmäßig und selbständig die Versionen externer Abhängigkeiten und kann automatisiert Merge Requests erzeugen.  
Diese werden in einem Feature-Branch deployt und können über die Ende-zu-Ende-Tests in der Pipeline validiert werden.  

Dies **ermöglicht es**, die Plattform kontinuierlich **aktuell**, **sicherheitsgeprüft** und **stabil** zu halten.

### Release-Prozess

Nach erfolgreicher Integration in die Staging-Umgebung kann über das GitLab-Webinterface der **automatisierte Release-Prozess** ausgelöst werden.  
Dabei wird automatisch eine **Release-Notes-Datei** aus den Commit-Informationen generiert und die **Versionsnummer** entsprechend erhöht.

Auf Grundlage der Pipeline kann ein **Rolling-Update-Verfahren** implementiert werden.  
Dieses **ermöglicht es**, Aktualisierungen im laufenden Betrieb durchzuführen und Ausfallzeiten einzelner Services zu minimieren.  
Dadurch können Updates während der regulären Arbeitszeit eingespielt werden.  

Zur Sicherung der Betriebsstabilität werden an Arbeitstagen unmittelbar vor Wochenenden oder Feiertagen keine Releases durchgeführt.


### Test und Qualitätssicherung

Die Funktionsfähigkeit des Update-Prozesses kann in einer dedizierten **Testumgebung** automatisiert überprüft werden.  
Dabei kann zunächst die vorherige Version der Plattform installiert und anschließend innerhalb der Pipeline ein vollständiges Update durchgeführt werden.  

Ein nachgelagerter **Ende-zu-Ende-Test** stellt sicher, dass das Update erfolgreich, reproduzierbar und mit minimaler Beeinträchtigung der Plattformdienste durchgeführt wurde.

Dieser Prozess **ermöglicht es**, den Betrieb vollständig **reproduzierbar** zu gestalten und sicherzustellen, dass **kein verborgenes Expertenwissen** für Installation oder Aktualisierung erforderlich ist.


## Kontinuierliche Bereitstellung

Der hohe **Automatisierungsgrad** der Build- und Deployment-Pipelines kann dazu **genutzt werden**, täglich neue Releases zu erstellen und auszurollen.  
Dadurch können **Fehlerkorrekturen (Bugfixes)** und kleinere Verbesserungen sehr kurzfristig bereitgestellt werden.

