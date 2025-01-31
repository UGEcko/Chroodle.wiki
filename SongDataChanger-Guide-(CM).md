# Song Data Changer (W/ Demucs)
(UPDATE: Try using the provided demucs rar first before downloading the fixed one, if it doesnt work, check step 2.)
SongDataChanger is a super helpful CM Plugin (Works with V0.10) that lets you extract stems (Vocals,Drums,Bass, etc..) and changes it while in the editor (And a couple other features, but this is specific to the Demucs feature).

(NOTE: THIS IS NOT MY PLUGIN. IVE MADE THIS PAGE TO FIX SOME OF THE ISSUES IVE EXPERIENCED WITH THE INSTALLATION PROCESS, AND TO PROVIDE HELPFUL INFO.)

## Installation
1) Download and install the Song Data Changer plugin to chromapper ( [Link](https://github.com/rynan4818/ChroMapper-SongDataChanger/releases/tag/v0.1.0) )
2) Download the [fixed rar file](https://drive.google.com/file/d/1R3PZx5I_KFuQQT_jOAmzcCEz-EHStuTX/view?usp=sharing) containing the Demucs fancy stuff to a directory (That isn't Desktop, and doesn't contain multi-byte characters. Ex: Japanese Characters)
3) In the Demucs folder, open the `python-3.9.13-embed-amd64` folder, and in the address bar type in `cmd` to open the terminal. This opens the terminal in the `python-3.9.13-embed-amd64` folder.
4) If you do *not* have a GPU, please type in ``FixedInstallCPU.BAT``. If you DO have a GPU; ``FixedInstallCUDA.BAT``. Wait for this to be installed. This may take a while (Especially if you're downloading the CPU version). After installation, you can move on to using this in the Plugin.

<hr>

## Usage
1) Open the SongDataChanger tab in the CM editor.
2) Select the method of separation by clicking the ``Batch File Select`` button. Go to the main Demucs folder to find the [8 different batch files](https://docs.google.com/document/d/1WJGp74iTi1As-y6DhNzT3WCau2fgs5NKAsuX6NORFxc/edit#heading=h.t4245gq59he0).
3) Hit the ``Batch File RUN`` button to separate the stems of the song. This may take a while depending on which method you used. Wait until the terminal closes before you click the ``Song List Reload`` button.
4) You can now click the dropdown to reveal the different stems of the song. Select one, then click the ``Change`` button to switch to that stem.
5) Start cooking off those drums.

<hr>

**Info**: For clarification, this page was created because I noticed when installing the program, it threw many errors. I then found out running everything the batch file ran in the terminal worked as well, so I just stripped everything that "broke" the installer, and now you just open the folder the batch file originally ran on. 

Original links: 

[Plugin](https://github.com/rynan4818/ChroMapper-SongDataChanger)

[Demucs Drive](https://drive.google.com/drive/u/0/folders/1bm_OMCmlPIrX1vOgWgVwGNfBB4HrXUnA)

[Demucs Instructions](https://docs.google.com/document/d/1WJGp74iTi1As-y6DhNzT3WCau2fgs5NKAsuX6NORFxc/edit)