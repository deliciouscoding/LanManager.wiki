## CHAT

**Matrix**
	https://matrix.org/docs/spec/  Matrix -  offenes Chat Protokoll (ablösung von IRC)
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
	
	**Load Iso mit C#  -> RAM? **
`
	using (FileStream isoStream = File.Open(@"C:\temp\sample.iso"))
{
  CDReader cd = new CDReader(isoStream, true);
  Stream fileStream = cd.OpenFile(@"Folder\Hello.txt", FileMode.Open);
  // Use fileStream...
}
`	
	From <https://www.codeproject.com/Questions/985811/How-Do-I-Open-An-Iso-File-With-File-Eplorer-Using> 
	
	

