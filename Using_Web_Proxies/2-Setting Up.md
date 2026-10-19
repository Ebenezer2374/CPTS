Setting Up Burp Suite and ZAP: Study Notes
HTB Academy, CPTS path. Quick-reference summary of the "Setting Up" section of the Web Proxies module.
1. Overview
• Burp and ZAP both run on Windows, macOS and any Linux distribution.
• Both are pre-installed on PwnBox (bottom dock or top bar menu) and on common pentest distros such as Parrot and Kali.
• Install steps only matter if you want the tools on your own VM.
• Both rely on a Java Runtime Environment (JRE). It is normally bundled with the installer. If not, install a JRE separately.
2. Burp Suite Setup
Installing and launching
• Download from Burp's download page and run the installer for your OS (Windows, Linux or macOS). Steps vary a little by OS but are straightforward.
• Launch from the terminal with burpsuite, or from the application menu.
• JAR alternative: download the JAR (works on any OS with a JRE) and run it by double-clicking or from the command line:
java -jar </path/to/burpsuite.jar>
First start: project prompt
Edition
Project options
Community (free)
Temporary project only. Progress cannot be saved to disk.
Pro / Enterprise
Temporary project, new project on disk, or open an existing project
• Saving a project matters mainly for huge web apps or long jobs like an Active Web Scan.
• Otherwise, a temporary project each time is usually fine.
First start: configuration prompt
1. Choose Temporary project, then continue.
2. Choose Use Burp Defaults (the alternative is Load from configuration file).
3. Click Start Burp.
Later, once you use Burp heavily, you can customize your configuration and load it on startup.
3. ZAP Setup
• Download from ZAP's download page, pick the installer for your OS, and follow the basic install steps.
• Also available as a cross-platform JAR, launched with java -jar or by double-clicking.
• Launch from the terminal with zaproxy, or from the application menu.
• Difference from free Burp: ZAP prompts you to create a persistent session or a temporary one.
• For small jobs, choose No (do not persist) to use a temporary project. Persisting is for big projects that run over several days.
• ZAP's persistence options: persist with a timestamp, specify a name and location, or do not persist.
• After this, ZAP is running and ready for proxy setup (covered in the next section).
4. Burp vs. ZAP: Setup Comparison

Burp Suite
ZAP
Launch command
burpsuite
zaproxy
JAR launch
java -jar burpsuite.jar
java -jar on the ZAP JAR
Needs Java
Yes (usually bundled)
Yes (usually bundled)
Saving projects
Pro/Enterprise only
Offered at startup
Temporary project
Only option in Community
Choose "No" at the persistence prompt
5. Quality-of-Life Tip: Dark Theme
• Burp: Burp > Settings > User interface > Display, then set theme to dark.
• ZAP: Tools > Options > Display, then set Look and Feel to Flat Dark.
6. Key Takeaways
1. Both tools are pre-installed on PwnBox, Kali and Parrot, so own-VM installs are optional.
2. Both need a JRE. The JAR file with java -jar works on any OS.
3. Launch commands: burpsuite and zaproxy.
4. Burp Community can only use temporary projects. Saving to disk is a Pro feature.
5. Pick Temporary project and Burp defaults for normal practice work.
6. In ZAP, answer No to the persistence prompt for a temporary session.
7. Quick Review Questions
• What command launches Burp from the terminal? And ZAP?
• What do you need installed to run the JAR versions?
• Why can't Burp Community save your progress?
• When is it worth saving a project instead of using a temporary one?
• Where do you change the theme to dark in each tool?