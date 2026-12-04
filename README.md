# S5Mars_Demo
## Presentation Slides

### Create Virtual Environment and Install Requirements
   ```
   python -m venv .venv
   ```
Activate it (needed in every new terminal):
   - Windows PowerShell: `.\.venv\Scripts\Activate.ps1`
   - Windows Command Prompt: `.venv\Scripts\activate.bat`
   - macOS / Linux / Git Bash: `source .venv/bin/activate` (Git Bash: `source .venv/Scripts/activate`)

Install the requirements into the environment:
   ```
   pip install -r requirements.txt
   ```

### Download model weights 
Googledrive (https://drive.google.com/drive/folders/1o5ykFrOY2EB5i0MjKycba0z0j_Ag0HEK?usp=sharing) and place into folder `demo/checkpoints`

### Download Dataset
https://drive.google.com/file/d/130R5z9v2NChVuseNDsH0zSTMolteELkO/view?pli=1, extract the folder into the repository. It should be named `/S5Mars_data` if done correctly.

### DINOv2 code (first run only)
The DINOv2 model downloads its code from GitHub the first time it runs, so the first run requires an internet connection.

### To Launch the Demo:
`python -m demo.app`

To create cached segmentation for quick demo (aprox. 10min on cpu)
`python -m demo.precompute`