Standard Process for Importing New Components

When you download a new component (like an STM32 variant, sensor, or radio module) from sources like SnapEDA, SamacSys, or Ultra Librarian, follow this exact workflow to keep the repository clean and tracked:

Step 1: Archive the Raw Source Files

1. Create a new subfolder inside components/partFiles/ named after your component (e.g., partFiles/SX1280\_Radio/).
2. Extract your downloaded manufacturer folder (containing the raw .sym, .mod, or .step files) into that new subfolder.

Step 2: Import the Schematic Symbol

1. In KiCad, open the Symbol Editor.
2. Select Components library in the left sidebar.
3. Click File > Import Symbol...
4. Navigate to the folder you created in Step 1, select the manufacturer's symbol file, and click Open.
5. Save the library (Ctrl + S or Cmd + S).

Step 3: Import the PCB Footprint

1. In KiCad, open the Footprint Editor.
2. Select Components library folder in the left sidebar.
3. Click File > Import Footprint...
4. Navigate to your folder from Step 1, select the manufacturer's footprint file (.kicad\_mod or .mod), and click Open.
5. Click File > Save As...
6. Ensure Components is selected as the destination library, give it a clean descriptive name, and hit Save.

Step 4: Link Symbol to Footprint

1. Go back to the Symbol Editor, open your newly imported symbol.
2. In the top toolbar, open Symbol Properties (the gear icon).
3. Find the Footprint field, click the library browser button, navigate to Components, and select the corresponding footprint you just imported.
4. Save your changes.

