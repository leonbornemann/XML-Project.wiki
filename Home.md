Welcome to the XML-Project wiki!

**Rest-Webservice in Eclipse einrichten und nutzen:**
- Importieren von XML-Projekt in den eigenen Workspace
- Wenn Errors in XML-Dateien auftreten, Validierung ausschalten -> Window - Preferences - Validation: Haken bei XML-Schema Validtor, XML Validator und XSL Validator bei manual und build entfernen
- Installieren von Tomcat7 (oder anderer wie gewünscht). In der Regel ist das ein zip-Archiv, welches einfach entpackt wird. 
- Exportieren des Projektes in \tomcat-installations-verzeichnis\webapps als .war-Datei.
- In Eclipse: Server View öffnen und den Tomcat einstellen. Wenn der Server in der View erscheint, Doppel-klick auf den Server, es öffnet sich eine Overview. WICHTIG: Bei Server Locations, wähle "Use Tomcat installation (takes control of Tomcat installation)".
- Starten des Servers (im Log sollte irgendwo Deploying XML-Project zu sehen sein)
- Im Browser "http://localhost:8080/XML-Project/quiz/hello/question" aufrufen (falls 8080 als default Port gewählt würde).

**Edit**
- Alternativ als alles in Eclipse durchzuführen kann man auch einfach Tomcat starten (bei mir liegt es in C:\Program Files\Apache Software Foundation\Tomcat 7.0\bin  -> Tomcat7) und dann die gennante URL im Browser aufrufen. Trotzdem sollte das .WAR file des Projekts im webapps Verzeichnis liegen, denn sonst kann es Tomcat nicht entpacken.





