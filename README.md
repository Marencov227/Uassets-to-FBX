[README.txt](https://github.com/user-attachments/files/36981659/README.txt)
.uasset -> FBX CONVERTER  (Windows 11)
======================================
(Español: ver LEEME.txt)

OPEN
- Double-click "Abrir conversor.bat". The 5 files must stay together:
  Abrir conversor.bat, Iniciar.ps1, Conversor.ps1, export_fbx.py and texturas_modelos.py
- No black window stays open (it may blink for half a second).
- You can also drag folders, .uasset files or archives onto the .bat.

LANGUAGE
- Top right there is a flag: click it and choose Español or English.
  The whole window switches instantly and the choice is remembered.

REQUIREMENT
- Unreal Engine installed (free, Epic Games Launcher). The converter finds it on its
  own; if not, use "Find Unreal…". It must be the pack's version or a newer one.

HOW TO USE
1. LEFT: drag .uasset files, pack folders or archives
   (.zip, .rar, .7z, .tar, .gz…). Each one shows the folder it will go to:
     📦 ARPG_Warrior.zip  ->  ARPG_Warrior
   If two different packs have the same name, the second one becomes "Name (2)".
   Archives: opened with WinRAR or 7-Zip if you have them, otherwise with what
   Windows 11 includes. Split RARs: drag part 1. Password-protected: extract them yourself.

2. RIGHT, "Keep only":
     Textures / 3D models / Animations
       "with the character included": each animation includes the mesh (shows in any viewer)
     Also .glb: besides the .fbx, one file with the model and its textures inside
     Sort by type: Models / Textures / Animations folders inside each pack
     Textures as: PNG, JPG or TGA, and a maximum size (4K, 2K, 1K, 512)
       (textures with transparency stay PNG even if you choose JPG)

3. Convert. You can Cancel. The top shows progress and the time left.
   Packs that don't overlap are converted together (faster).

4. SAVE: every converted file has a checkbox (all checked by default).
   - Uncheck what you don't want, or use the search / filter + Check / Uncheck.
   - "Save as… (N)" saves only what is checked, to the folder you choose.
   - The button stays: you can save again, to another folder or with another selection.
     Saved items say "💾 saved". When closing, it warns you if something wasn't saved.

MODELS COME OUT WITH THEIR TEXTURES APPLIED
- FBX: every material is connected to its textures (color, normal, emissive,
  roughness, metallic). Any program opens it already textured, finding the textures
  in their folders (that's why they are always saved together with the model).
- .glb: the textures go INSIDE the file (you can move it anywhere on its own).
- Textures used by a model are always exported, even if "Textures" is unchecked.
- Packed textures (_RMA, _ORM…: roughness + metallic + occlusion in one image):
  split into _Rugosidad (roughness) and _Metal for the FBX, and rearranged for the .glb.
- If a model comes out white: in Unreal that model has no materials assigned
  (happens in some packs). Drag the project's whole Content folder.

FILES THAT ARE SAVED
- The .fbx, .glb and textures you checked, inside each pack's folder.
- Saving a model also saves its textures (even if they are not checked).
- materiales.json (only when saving models): which texture goes in each channel of
  each material (color, normal, roughness, ORM…). Meant for a future Blender add-on.

ANIMATIONS
- Montages, BlendSpaces and AnimBlueprints are not exported (they don't exist in FBX).
- If animations fail: drag the project's whole "Content" folder
  (many packs use Unreal's mannequin skeleton, which lives outside the pack).
- In Blender (Import FBX > Armature): uncheck "Automatic Bone Orientation" if
  bones look twisted; if it comes out 100 times bigger, use scale 0.01.

IF SOMETHING FAILS
- A message appears and the details are saved in  %APPDATA%\UassetToFBX\error.txt
- "View Unreal log" shows what Unreal did in the last conversion.
- Settings (last folder, where Unreal is, language):
    %APPDATA%\UassetToFBX\config.json   (delete it = start from scratch)
- It doesn't work with files ripped from games (.pak "cooked"): Unreal can't open them.
- Special textures (high dynamic range, 16-bit) come out as EXR or HDR.
