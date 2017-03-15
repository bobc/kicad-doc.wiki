## How to install local Footprint libraries


(Tested with Kicad 4.0.2)
                        
Using KiCad:

N.B this gets latest footprints from github, may be incompatible with your currently installed data.

1. Start Kicad
2. Open pcbnew
3. Select menu option Preferences->Footprint Libraries Manager
4. Delete all the libraries in the Global Libraries list
5. Click "Append with Wizard"
6. Select "Github repository"
7. Enter "https://github.com/KiCad"
7. Select "Save a local copy to"
8. Click browse and select a new folder e.g. "c:\kicad\footprints" (create folder if it does not exist)
9. Click Next
10. Click Select all
11. Click Next
12. Wait while libraries are checked
13. (some libraries may be marked INVALID, not sure why...)
14. Click Next
15. Select "To global library configuration ..."
16. Click Finish
17. Wait while libraries are downloaded.
18. Check - open the Footprint Libraries Manager, you should have about 84 libraries in the list with the local path specified.
19. Click OK
19. Close Kicad and restart
20. Note: KISYSMOD will still show default location, this does not matter. 