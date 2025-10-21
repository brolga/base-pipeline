
Shared responsiblity Modell



# base cluster
Für die Basisdienste im Kubernetes-Cluster (z. B. Ingress, Cert-Manager, Network Policies) hat teuto.net ein Helm-basiertes Basispaket entwickelt, das nachgelagerte Helm-Charts automatisch verwaltet und konfiguriert. Diese GitOps-basierte Automatisierung wird mit FluxCD umgesetzt. Das Helm-Paket wird regelmäßig aktualisiert und über ArtifactHub veröffentlicht. https://artifacthub.io/packages/helm/teuto-net/base-cluster



# teuto.net Base Pipeline

Wir haben die teuto.net base pipeline entwickelt um die folgenden Ziele verfolgen zu können.

* gemeinsame Versionierung der Plattform und Dokumentation in einem **Git Monorepo**,
* automatisierte und auditierbare **Entwicklungs- und Deploymentprozesse**,
* automatisiertes Testen und **Qualitätssicherung**,
* **Monitoring** zentraler Betriebsparameter,
* Lokale Deploybarkeit auf dem Laptop des Entwicklers 
* **Modularisierbarkeit** mittels Helm Pakete
* automatisierter Releaseprozess
* automatisches einspielen von Updates mittels Renogvate Bt 



Zur Automatisierung von Software-Updates wird der Renovate Bot eingesetzt. Dieser überprüft regelmäßig die Versionen externer Abhängigkeiten und erstellt automatisiert Merge Requests zur Aktualisierung. Die Änderungen werden in der Pipeline getestet, sodass die Plattform kontinuierlich aktuell, sicherheitsgeprüft und stabil bleibt.

Die zugrunde liegende Base-Pipeline für Release-Management und Qualitätssicherung ist Open Source und unter  https://tickets.teuto.net/teuto-public/base-pipeline öffentlich einsehbar.
![teuto.net Base Pipeline](base-pipeline.svg)


#### Updates und Releases
Die Pipeline ist darauf ausgelegt das alle Backend und Frontend Sevices der Applikation Plattform in einem Git-Monorepo verwaltet werden.
Dadurch  wird es möglich alle Services gemeinsam zu Versionieren, zu testen und zu deployen. 

Alle  Backend und Frontend Sevices der Applikation Plattform können gemeinsam in einem Git-Monorepo verwaltet werden. Die vollständige Konfiguration der Plattform, einschließlich der Containerdefinitionen, kann versioniert im Git abgelegt und über automatisierte Deployment-Pipelines in GitLab ausgerollt werden.

Neue Plattformfunktionen werden in Feature-Branches entwickelt und getestet. Für jede Entwicklung kann automatisiert eine eigene, isolierte Plattforminstanz gestartet werden, sodass mehrere Feature-Umgebungen parallel und unabhängig betrieben werden können. Es können Ende zu Ende Tests in die Pipeline integriert werden. Durch MergeRequest Review nach dem Vier-Augen-Prinzip können die Änderungen geprüft werden bevor sie in den Staging-Branch übernommen werden.

Diese Feature Branches können zur Automatisierung von Software-Updates durch den Renovate Bot genutzt werden. Dieser kann regelmäßig und selbständig die Versionen externer Abhängigkeiten prüfen und automatisiert einen Merge Requests erzeugen. Diese Merge Request wird in einen Feature Branch deployed und kann über den Ende-zu-Ende test in der Pipeline validiert werden, sodass die Plattform kontinuierlich aktuell, sicherheitsgeprüft und stabil bleibt.

Nach erfolgreicher Integration in die Stagingumgebung kann Über das GitLab-Webinterface kanschließend der automatisierte Release-Prozess ausgelöst werden. Im Rahmen dieses Prozesses wird automatisch eine Release-Notes-Datei aus den Commit-Informationen generiert und die Versionsnummer entsprechend erhöht.

Auf grundlage der Pipelione ist es möglich, Rolling Updates zu implementieren. Dieses Verfahren ermöglicht Aktualisierungen im laufenden Betrieb, bei denen die nicht-Verfügbarkeit einzelner Services minimiert wird. Dies ermöglicht das Einspielen von updates während der regulären arbeiotszeit. um die Betriebsstabilität weiter zu verbesser werden An Arbeitstagen unmittelbar vor Wochenenden oder Feiertagen werden keine Releases durchgeführt, 

Die Funktionsfähigkeit des Update-Prozesses kann in einer dedizierten Testumgebung automatisiert geprüft werden. Dabei wird kann zunächst die Plattform in der vorherigen Version installiert und anschließend innerhalb der Pipeline ein vollständiges Update durchgeführt. Ein nachgelagerter Ende-zu-Ende-Funktionstest stellt sicher, dass das Update erfolgreich, reproduzierbar und mit minimaler Beeinträchtigung der Plattformdienste durchgeführt wurde.

Dieser Prozess gewährleistet, dass der Betrieb vollständig reproduzierbar bleibt und kein verdecktes Expertenwissen für Installation oder Aktualisierung erforderlich ist.

Der hohe Automatisierungsgrad der Build- und Deployment-Pipelines ermöglicht es, täglich neue Releases zu erstellen und auszurollen. Dadurch können Fehlerkorrekturen (Bugfixes) und kleinere Verbesserungen sehr kurzfristig bereitgestellt werden. 





