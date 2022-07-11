# Setting Up Project on New PC

Occasionally a PC format is necessary to spruce things up. There's a few things that need to be done in this case to ensure the repository is working correctly.

This repository is built with the idea that there is a "source" Minecraft instance which supplies the necessary config (and other) files for the modpack. In order for these to properly update in the repo we need to make sure the repo is linked to this instance so changes are picked up when made and tested in the instance.

## Setup Steps

1. Clone the repo to the desired location
2. Setup the "source" CurseForge-managed Minecraft instance
    1. Copy the config/kubejs/scripts/resourcepacks (optional) files from the cloned repo to the source instance
3. Delete the config/kubejs/scripts folders from the repo
4. Create a directory junction between the repo and the source Minecraft instance for each of the folders you deleted
    * Example: `mklink /J config "<path to managed Minecraft instance>\config"`
