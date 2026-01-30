# lolbin-land-of-living-binaries-

### What Are LOLBins?

LOLBins, or "Living Off the Land Binaries," refer to legitimate, pre-installed executables and tools in operating systems (primarily Windows, but also applicable to macOS and Linux) that can be repurposed by attackers for malicious activities. These are not inherently malicious but are abused to "live off the land"—meaning adversaries use what's already available on the system to evade detection, blend into normal operations, and achieve goals like reconnaissance, persistence, privilege escalation, lateral movement, or payload execution. This technique is popular in fileless attacks because it avoids introducing new files that might trigger security alerts.

From a red teaming perspective, LOLBins are valuable for simulating real-world threats in authorized penetration tests. They allow testers to mimic advanced persistent threats (APTs) by exploiting trusted tools, helping identify gaps in monitoring and defenses. Below, I've listed 20 common LOLBins (focusing on Windows examples, as they're the most documented), progressing from basic utilities to more advanced ones. For each:

- **LOLBin**: The binary or tool name.
- **Legitimate Use**: What it's designed for.
- **Red Teaming Insight**: High-level conceptual application in a simulated attack scenario (educational only; always obtain permission for testing).

This list is drawn from common cybersecurity resources and focuses on awareness rather than exploitation details.

1. **LOLBin**: cmd.exe  
   **Legitimate Use**: Command Prompt for executing commands and scripts.  
   **Red Teaming Insight**: Used to run batch commands quietly for initial reconnaissance, testing command execution monitoring.

2. **LOLBin**: powershell.exe  
   **Legitimate Use**: Scripting environment for automation and system management.  
   **Red Teaming Insight**: Executes scripts for downloading tools or querying system info, assessing script block logging effectiveness.

3. **LOLBin**: certutil.exe  
   **Legitimate Use**: Manages certificates and downloads certificate revocation lists.  
   **Red Teaming Insight**: Downloads files from remote sources without suspicion, simulating payload staging to evaluate network egress controls.

4. **LOLBin**: wmic.exe  
   **Legitimate Use**: Windows Management Instrumentation Command-line for system queries.  
   **Red Teaming Insight**: Gathers hardware/software details or executes remote commands, probing for lateral movement detection.

5. **LOLBin**: rundll32.exe  
   **Legitimate Use**: Runs functions from DLL files.  
   **Red Teaming Insight**: Loads malicious DLLs for code execution, testing process injection defenses.

6. **LOLBin**: regsvr32.exe  
   **Legitimate Use**: Registers DLLs in the registry.  
   **Red Teaming Insight**: Executes scripts or downloads via proxy, bypassing application controls in proxy-aware environments.

7. **LOLBin**: mshta.exe  
   **Legitimate Use**: Executes HTML applications (HTA files).  
   **Red Teaming Insight**: Runs JavaScript/VBScript for persistence, evaluating HTML app restrictions.

8. **LOLBin**: msiexec.exe  
   **Legitimate Use**: Installs MSI packages.  
   **Red Teaming Insight**: Installs or executes remote packages, simulating software deployment abuse.

9. **LOLBin**: msbuild.exe  
   **Legitimate Use**: Builds Visual Studio projects.  
   **Red Teaming Insight**: Compiles and runs inline code tasks, testing build process monitoring.

10. **LOLBin**: cmstp.exe  
    **Legitimate Use**: Installs Connection Manager profiles.  
    **Red Teaming Insight**: Bypasses UAC for elevated execution, assessing privilege escalation paths.

11. **LOLBin**: cscript.exe  
    **Legitimate Use**: Runs VBScript or JScript scripts.  
    **Red Teaming Insight**: Executes scripts for keylogging or data exfiltration, probing script host defenses.

12. **LOLBin**: wscript.exe  
    **Legitimate Use**: Windows Script Host for automation scripts.  
    **Red Teaming Insight**: Similar to cscript, used for silent script running in background tasks.

13. **LOLBin**: at.exe  
    **Legitimate Use**: Schedules tasks (deprecated in newer Windows).  
    **Red Teaming Insight**: Sets up scheduled executions for persistence, testing task scheduler oversight.

14. **LOLBin**: schtasks.exe  
    **Legitimate Use**: Manages scheduled tasks.  
    **Red Teaming Insight**: Creates remote tasks for lateral movement, evaluating task creation logs.

15. **LOLBin**: bitsadmin.exe  
    **Legitimate Use**: Manages Background Intelligent Transfer Service jobs.  
    **Red Teaming Insight**: Downloads files in the background, simulating resilient transfers.

16. **LOLBin**: sc.exe  
    **Legitimate Use**: Manages Windows services.  
    **Red Teaming Insight**: Starts/stops services for disruption or injection, testing service control monitoring.

17. **LOLBin**: net.exe  
    **Legitimate Use**: Manages network resources like shares and users.  
    **Red Teaming Insight**: Maps drives or adds users for access, assessing network command auditing.

18. **LOLBin**: reg.exe  
    **Legitimate Use**: Edits the Windows registry.  
    **Red Teaming Insight**: Adds keys for persistence or evasion, probing registry change detection.

19. **LOLBin**: taskkill.exe  
    **Legitimate Use**: Terminates processes.  
    **Red Teaming Insight**: Kills security processes to disable defenses, simulating anti-forensic tactics.

20. **LOLBin**: whoami.exe  
    **Legitimate Use**: Displays current user information.  
    **Red Teaming Insight**: Checks privileges during enumeration, helping map user context in tests.

For detection, focus on anomalous usage patterns, like unusual command-line arguments or parent-child process relationships, using tools like Sysmon or EDR solutions. If you're exploring this for red team exercises, resources like the LOLBAS project catalog these with examples (search for "LOLBAS project" for more).
