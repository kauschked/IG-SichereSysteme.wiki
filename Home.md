Welcome to the IG-SichereSysteme wiki!

# Projektauftrag

Ziel des Projektstudiums Robotik in diesem Semester ist die prototypische Realisierung der Simulation eines Fahrzeugs durch einen Pioneer 3DX Roboter. Mittels dieser Simulationsumgebung sollen einige Funktionalitäten des autonomen Fahrens realisiert werden. 

## Dazu sollen folgende Features realisiert werden:

-	Mittels einer 3D-Kamera (Realsense) sollen die jeweiligen Umgebungsdaten erfasst werden, aus denen die entsprechenden Umgebungsdaten abgeleitet werden
-	Es soll ein Planungssystem realisiert werden, das autonom eine Parklücke erkennt und  - sollte diese groß genug sein – den Einparkvorgang plant und durchführt.
-	Mithilfe der Sensordaten soll ein farbiges 3D-Umweltmodell erstellt werden, das mit Methoden der Computergrafik dargestellt werden kann.
-	Es soll ein Bahnplanungssystem realisiert werden, das basierend auf obigem Modell kollisionsfreie Wege von einer Start- zu einer Zielstellung plant
-	Diese geplanten Wege sollen reaktiv (d.h. unter Berücksichtigung aktueller Hindernisse, die mit der 3D-Kamera erfasst werden) abgefahren werden
-	Dem Roboter soll die Kinematik eines aktuellen Fahrzeugs (Ihrer Wahl) aufgeprägt werden. 
-	Als „Middleware“ für die Interaktion mit dem Roboter sollte ROS zum Einsatz kommen.
-	Die Steuerung soll – soweit möglich – auf dem Roboter auf einem BeagleBoneGreen (WLAN) erfolgen. Die Entwicklung auf dem Zielrechner soll nicht „self-hosted“ erfolgen.


[otherSite]