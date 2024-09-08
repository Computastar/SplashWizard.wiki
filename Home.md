# Customizing Intune Device Migration V7 with SplashWizard
## Introduction
Firstly Copilot came up with the name SplashWizard, not me, I'm not particularly imaginative when it comes to naming things, but apparently neither is Copilot 😜.  
In this project, I drew inspiration from the excellent [Start-SplashScreen](https://scloud.work/splash-screen-for-windows-start-splashscreen/) PowerShell script developed by [Florian Salzmann](https://www.linkedin.com/in/fsalzmann) to enhance the user experience of the [Intune Device Migration V7](https://github.com/stevecapacity/Intune-Device-Migration-V7/releases) tool by [Steve Wiener](https://www.linkedin.com/in/stevew25/). The goal was to create a more visually appealing and informative interface during the migration process.

Why SplashWizard?
The SplashWizard script provides a customizable splash screen that displays real-time updates on the progress of PowerShell scripts. At this point you may be asking yourself why I didn't just use Florian's script, and you'd be right to ask that, but for me, I needed to use it with Steve's Device Migration script. SplashWizard is designed to be called from within scripts, whereas Florian's script is designed to call existing scripts or snippets. I didn't want to mess too much with Steve's code so decided to create a method that can be called from within scripts.  This feature significantly improves user experience by offering:

**Simplicity:** Can be called from within the a script, still allowing execution of the code, whilst update an informative UI.  

**Security:** This is provided by locking user input whilst the screen is displayed.  

**Customisation:** Because this isn't a complied executable, you modify the windows layout to your specific needs. Word of warning XAML can be a tricky customer so be careful with syntax, but there numerous example on the interwebs of creating XAML forms.  


## Implementation
Step 1: Download and Customize SplashWizard files, place them all in the same folder.  

Step 2: Integrate with Intune Device Migration V7
Next, I integrated the customized SplashWizard script into the Intune Device Migration V7 tool. This involved modifying the existing PowerShell scripts to include calls to the SplashWizard functions.

        # Example integration in a migration script
        . $localPath\common.ps1
        
        Start-SplashWizard -NoCursor -TopMost
        Update-SplashWizard -HeaderText "Device Migration" -BodyText "initialising migration"
        
        if (!(IsAdministrator))
        {
            Update-SplashWizard -HeaderText "Device Migration" -BodyText "Needs to be run as Administrator"
            exitScript -exitCode 1 -functionName "IsAdministrator"
        }
        
        # Set Intune install tag
        New-Item -ItemType File -Path "$($localPath)\install.tag" -Force -Verbose
        
        # Check context
        $context = whoami
        log "Running as $($context)"

        Update-SplashWizard -HeaderText "Device Migration" -BodyText "Authenticating..."

Step 3: Run the calling script, in this case startmigration.ps1 and enjoy the show.




## Benefits
By incorporating the SplashWizard script, the Intune Device Migration V7 tool now provides a more user-friendly and informative interface. Users can see real-time updates on the migration process, which helps in reducing uncertainty and improving overall satisfaction. Additionally the Topmost parameter stops those pesky users messing with the process.

## Conclusion
The integration of the SplashWizard script into the Intune Device Migration V7 tool demonstrates how leveraging existing tools and scripts can enhance the functionality and user experience of custom solutions. This project highlights the importance of user feedback and real-time updates in complex processes like device migration.

I will post my customised version of [Intune Device Migration V7](https://github.com/stevecapacity/Intune-Device-Migration-V7/releases) shortly just completing some further testing. SplashWizard will be also make future appearance's in some upcoming projects I'm working on which I'll also share later.

Feel free to modify this draft to better fit your needs! If you have any specific details or additional sections you’d like to include, let me know