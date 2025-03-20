These are notes for me and my env:

1. Open Windows PowerShell, run build-full.ps1
1. Move gallery\third-party to desktop
1. Copy var\desktop\* to desktop
1. Import
1. Open WSL
1. Make sure ur at a pwsh loc
1. Run /mnt/c/github/dbatools.library/build/build-core.ps1
1. Open Windows Core Pwsh and run the commented out code in build-core.ps1
1. Remove .vs from the dirs
In dbatools.psd1, up the version then


IsPrerelease = 'true'
Prerelease   = 'preview'

And that becomes  2024.3.9-preview