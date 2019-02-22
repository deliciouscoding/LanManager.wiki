# LINKS
## CHAT

**Matrix**
	https://matrix.org/docs/spec/  Matrix -  offenes Chat Protokoll (Ablösung von IRC)
	https://github.com/Half-Shot/matrix-dotnet-sdk  -> Matix SDK für  C#  (auch als NuGet Package)

**IRC**
	https://www.youtube.com/watch?v=Y5JPdwFwoSI  Youtube - HowTo IRC in Windows Forms
	https://tools.ietf.org/html/rfc1459 RFC


## GAMES

**Distribution**
	https://www.c-sharpcorner.com/blogs/how-to-access-network-drive-using-c-sharp Zugriff auf Windows Freigabe


**Installer**
	http://unattended.sourceforge.net/InnoSetup_Switches_ExitCodes.html  Setup.exe Parameter für automatisiertes **Installieren**
	http://www.jrsoftware.org/isdl.php  Setup.exe entpacken und Installer selbst editieren

**Images**
Mount/Unmount Images via PowerShell ( not Supported for Win7)
https://stackoverflow.com/questions/29582207/is-there-any-special-api-in-windows-8-to-mount-iso-files#
	
Load Iso mit C#  -> RAM?

From <https://www.codeproject.com/Questions/985811/How-Do-I-Open-An-Iso-File-With-File-Eplorer-Using> 
	
# ANFORDERUNGEN
- Sniffen der aktuellen Gamesession und broadcasten an alle Teilnehmer 
- Reporting System für Spiele -> Welche Version klappt besser als andere
- Unterstützung auch von NON-LAN-Games (Overwatch, PubG, etc..)	

# SIMPLE TEXT CHAT
STC ist ein einfaches  Textbasiertes Protokoll nach folgedem Aufbau: 

`Type[20]  | Dest[20] |  Source[16] | Payload[1500]     Netto:1556   + Delimiter`

Delimiter = ";"

Bsp einer Message:
* Typ: "chat"
* Dest: ""
* Src: "klaus"
* Payload: "Hi Leute wie geht’s? ;)"

; wird zu <:> Escaped  - Besseres Escaping.. 

Message aufm TCP-Stream: "chat;;klaus;Hi Leute wie geht’s? <:>)"  

Der Teilnehmer "server" ist reserviert für den Server.
Optional Randomisierte ID


Typ:
* "chat"  - Ist rein für Übertragung der Textnachrichten -> Payload wird an Empfänger zur Textausgabe übertragen
* "vote" - Dient zum initiieren einer Voting instanz (siehe Voting)
* "info"  - Dient zum Austausch von Control Informationen idR. Werden diese vom Server versendet
* "hello"/ "bye" : An/Abmeldenachrichten an den Server 
* 	
**Voting**
Voting instanzen dürfen pro Server nur 1malig aktiv laufen und sind für die Dauer 120s aktiv.
Ein Voting startet mit "!games?Item1:Item2:item3"  und bietet in dem Beispiel Item1, Item2, Item3 zur Wahl an.
Clients können dann per "!Item1" ihre Stimme für zB. Item1 abgeben.
Jeder Client hat nur eine Stimme die aber während der Votingsession jederzeit geändert werden kann.
	
Nach den 120 Sekunden verkündet der Server den Gewinner des Votings. 
Optional die ganze Liste inkl. Anzahl Stimmen.
Optional Server startet Stichwahl wenn es mehrere "Gewinner" gibt.
	
**Hello/Bye**
Die "hello" Message dient dazu den Usernamen  für den Chat bekannt zu machen. Die Nachricht wird vom Client
An den Server gesandt und dieser sendet dies entsprechend an alle Clients weiter.
Die Clients können dann den Teilnehmer in eine Liste aufnehmen sodass alle wissen, wer an dem Chat teilnimmt.
	
Die "bye" Message dient zum Abmelden des Clienten vom Chat.
	
Ein Umbenennen eines Benutzer muss über ein "bye" für den alten Benutzernamen und ein "hello" mit dem Neuen initiiert werden.


Dest/Src:
Destination und Source sind einfache Stringfelder. Als Source sollte der Benutzername verwendet werden unter dem man sich im Chat anmeldet. Doppelte Benutzernamen sind verboten. Der Benutzername "server" ist für den Server reserviert. Optionale könnte der Server auch eine randomisierte id anstelle des "Server" namens bekommen..


     
