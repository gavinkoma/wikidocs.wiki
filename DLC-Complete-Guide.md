*A practical guide for tracking rats using DeepLabCut (DLC) and remote GPU setup via SSH tunneling and VNC.*

## DLC Quick Reference

**Refer to README.txt file on each GPU to detemine startup requirements!**

```bash
deeplabcut.create_new_project('ProjectName', 'initials', ['path/to/video1', 'path/to/video2'], working_directory='path/to/working_directory', copy_videos=False)

deeplabcut.add_new_videos('config_path', ['path/to/video4', 'path/to/video5'], copy_videos=False)

deeplabcut.extract_frames('config_path', crop=False, userfeedback=True)

deeplabcut.label_frames('config_path')

deeplabcut.create_training_dataset('config_path', num_shuffles=1)

deeplabcut.train_network('config_path', maxiters=200000)

deeplabcut.evaluate_network('config_path', plotting=True)

deeplabcut.analyze_videos('config_path', ['path/to/video1', 'path/to/video2'], shuffle=1, save_as_csv=True, destfolder='path/to/analyzed/parent/directory)

deeplabcut.create_labeled_video('config_path', ['path/to/video1', 'path/to/video2'], draw_skeleton=True, destfolder='path/to/analyzed/parent/directory)

deeplabcut.extract_outlier_frames('config_path', ['videofile_path'])

deeplabcut.refine_labels('config_path')

deeplabcut.merge_datasets('config_path')
```

Repeat steps 8–15 as needed. To finish:

```bash
ctrl+d
y
source deactivate DLCdependencies
```

---

## Wormhole Configuration for PC (not Mac)

### Step 1: Download & Install PuTTY

[PuTTY Download Page](https://www.chiark.greenend.org.uk/~sgtatham/putty/)

PuTTY allows you to create a secure SSH tunnel between your local computer and a remote GPU server.

### Step 2: Download & Install TightVNC

[TightVNC Download Page](https://www.tightvnc.com/?f=va)

This enables Virtual Network Computing (VNC), allowing you to view the remote GPU’s desktop environment.

### Step 3: Generate SSH Keys

1. Open **PuTTYgen**.
2. Select **RSA**, then click **Generate** and move your mouse as instructed.
3. Set a **passphrase**.
4. Copy the **public key** to a text file and save both keys securely.
5. Share only the **public key** with the host machine administrator.

### Step 4: SSH Configuration

1. Open **PuTTY**.
2. Enter the **GPU IP address** and **port** (usually 22), then save the session.
3. Under **Connection → Data**, set your **Auto-login username**.
4. Under **Connection → SSH → Tunnels**, add source ports (e.g., 5901, 5902, 5903). Enter each one’s destination as `<GPU_IP>:590#` and click **Add**.
5. Save the session.

---

## Wormhole Startup Guide for PC (not Mac)

### Step 1: Establish SSH Tunnel

```bash
# In PuTTY:
# Load your saved session, open SSH>Tunnels, select IP ending in 5901, click Open
```

Enter your password when prompted (characters will not appear).

If successful, you’re in.

### Step 2: Start a VNC Server

```bash
vncserver
```

If the response is `ImageProcessing:1`, use port 5901. If `ImageProcessing:2`, reconnect with 5902, and so on.

Kill a VNC session:

```bash
vncserver -kill :1
```

### Step 3: Open Remote Desktop

1. Launch **TightVNC Viewer**.
2. Enter your IP ending in the corresponding `590#`.
3. Click **Connect** and enter the VNC password (set up by host).

> **Tip:** Some programs (like VLC or Sublime Text) must be used instead of defaults when using Linux remotely.

---

## Introduction to DeepLabCut

DeepLabCut (DLC) is a powerful open-source toolkit for markerless pose estimation in animals. This guide focuses on essential workflows for rat tracking.

**References:**

* [Nature Protocols DLC Guide](https://www-nature-com.libproxy.temple.edu/articles/s41596-019-0176-0)
* [Mouse Motor Lab DLC Page](http://www.mousemotorlab.org/deeplabcut)
* [DLC GitHub Repository](https://github.com/DeepLabCut)

---

## Opening DeepLabCut

### Step 1: Activate DLC Environment

```bash
source activate DLCdependencies
```

### Step 2: Start Python

```bash
ipython3
```

### Step 3: Import DeepLabCut

```python
import deeplabcut
# or create a shortcut:
import deeplabcut as dlc
```

> **Coding Tips for Beginners:**
>
> * Capitalization and commas matter.
> * Spaces usually don’t (except in file names).
> * Use `ctrl+shift+C` / `ctrl+shift+V` to copy/paste in the terminal.
> * Use the **up arrow** to repeat previous commands.
> * Press **Tab** to autocomplete commands.

---

## Creating a Project

Before starting:

* Organize your folders and files.
* Ensure all video names are **unique**.

### Step 1: Create New Project

```python
deeplabcut.create_new_project('ProjectName','initials', ['path/to/video1','path/to/video2'], working_directory='path/to/working_dir', copy_videos=False)
```

### Step 2: Configure Project

Open the generated `config.yaml` in **Sublime Text** and set:

```yaml
bodyparts:
  - ASIS
  - Hip
  - Knee
  - Ankle
  - Toe
numframes2pick: 100
skeleton:
  - [ASIS, Hip]
  - [Hip, Knee]
  - [Knee, Ankle]
  - [Ankle, Toe]
```

---

## Adding New Videos

```python
deeplabcut.add_new_videos('config_path', ['path/to/video4', 'path/to/video5'], copy_videos=False)
```

> **Tip:** Setting `copy_videos=False` saves disk space by linking instead of duplicating video files.

---

## Manual Tracking

### Step 1: Extract Frames

```python
deeplabcut.extract_frames('config_path', crop=False, userfeedback=True)
```

Use the GUI to load videos, select ranges (~100 frames), and extract representative samples.

> **Pro Tip:** Label diverse animals and lighting conditions for better generalization.

### Step 2: Label Frames

```python
deeplabcut.label_frames('config_path')
```

Use GUI tools to pin points, zoom, and save progress. DLC creates `.csv` and `.h5` label files.

---

## Training the Network

### Step 1: Create Training Dataset

```python
deeplabcut.create_training_dataset('config_path', num_shuffles=1)
```

*Time: ~20 minutes*

### Step 2: Train Network

```python
deeplabcut.train_network('config_path', maxiters=200000)
```

*Time: ~8-10 hours*

### Step 3: Evaluate Network

```python
deeplabcut.evaluate_network('config_path', plotting=True)
```

*Time: ~1 hour*

---
## Analyzing and Outputting Labeled Videos

### Step 1: Analyze Videos

```python
deeplabcut.analyze_videos('config_path', ['path/to/video1', 'path/to/video2'], shuffle=1, save_as_csv=True, destfolder='path/to/analyzed/parent/directory)
```

### Step 2: Create Labeled Videos

```python
deeplabcut.create_labeled_video('config_path', ['path/to/video1', 'path/to/video2'], draw_skeleton=True, destfolder='path/to/analyzed/parent/directory)
```

### Step 3: Visual Assessment

Take time to look through videos and assess which markers are inaccurate. Determine if more training or refinement is required. We have had success with both methods: adding more manually labeled videos without refinement, or refining poorly labeled markers.

> **Coding Tips for Beginners:**
> The following code will allow you to generate one single list of all videos within a parent directory. This is particularly helpful if you've trained a model that has notable accuracy and now you'd like to analyze ALL the videos of your dataset. This is assuming that your folder structure may look something like this (all original videos within ONE parent directory):
<pre>
parent_directory_original_videos/
├─ rat_type_1/
│  ├─ 2025-08-14/
│  │  ├─ condition_1/
│  │  │  └─ single_data/
│  │  ├─ condition_2/
│  │  │  └─ single_data/
│  │  └─ condition_3/
│  │     └─ single_data/
│  └─ 2025-09-02/
│     ├─ condition_1/
│     │  └─ single_data/
│     ├─ condition_2/
│     │  └─ single_data/
│     └─ condition_3/
│        └─ single_data/
└─ rat_type_2/
   ├─ 2025-08-14/
   │  ├─ condition_1/
   │  │  └─ single_data/
   │  ├─ condition_2/
   │  │  └─ single_data/
   │  └─ condition_3/
   │     └─ single_data/
   └─ 2025-09-02/
      ├─ condition_1/
      │  └─ single_data/
      ├─ condition_2/
      │  └─ single_data/
      └─ condition_3/
         └─ single_data/
</pre>

```python
import os
import os
os_command = ‘find /full/path/to/parent/directory/of/all/videos -type f -name “*.mp4”’
video_list = os.popen(os_cmd).read()
video_list = video_list.split(‘\n’)[:-1]
```
> video_list can now be used in place of ['path/to/video1', 'path/to/video2']

---

## Correcting Your Network

### Step 1: Extract Outliers

```python
deeplabcut.extract_outlier_frames('config_path', ['videofile_path'])
```

Select problematic videos; DLC will identify uncertain frames.

### Step 2: Refine Labels

```python
deeplabcut.refine_labels('config_path')
```

Adjust labels with a likelihood threshold (e.g., 0.85).

### Step 3: Merge Datasets

```python
deeplabcut.merge_datasets('config_path')
```

Repeat retraining and refinement until results are satisfactory.

> **Note:** The Shriners project achieved near-perfect results after 3–4 training iterations.

---

**Happy Training!** 🎉