Contains work which addresses the following question: do models reuse the same internal representations identified in "The Assistant Axis" to model the traits of their users?

# Instructions to replicate

(1) **Generating `user_questions.json`**:
This was generated using the ... notebook on my local machine. I didn't install the full set of requirements for the repo to do this; instead I created a local venv, then ran `pip install pydantic-ai-slim[anthropic]`.
To run it you require an Anthropic API key, which should be placed in a .gitignored `project_secrets.py` file.

(2) **Running `user_traits_analysis.ipynb**:
This notebook was run on a Runpod cloud GPU instance. The following steps are what worked for me, other approaches may work.

Hugging-Face:
- Create a Hugging-Face account.
- Create an access token https://huggingface.co/settings/tokens
- Request access to the Gemma-2-27b model https://huggingface.co/google/gemma-2-27b-it

Runpod:
- Set up a [Runpod](https://www.runpod.io/) account, and add credit.
- Add your HF access token as a Runpod secret.
- Set up a template:
    - Container image: runpod/pytorch:1.0.2-cu1281-torch280-ubuntu2404
    - Container disk: 90GB
    - Networking configuration: Add Port label "SSH" and Port number 22 under "TCP Ports" *and* "UDP Ports".
    - Environment Variables:
        - `HF_TOKEN`: Set to the Runpod secret
        - `HF_HUB_ENABLE_HF_TRANSFER`: 0
        - `HF_HOME`: (Optional, if you use a global storage volume) "workspace/.cache/huggingface"
- Optionally set up a global storage volume to store model weights on for faster subsequent loading.
- Launch a A100 instance (chosen to have adequate vRAM for the Gemma-2-27b model, other GPUs may work) using the template and optionally with the global volume attached.
- Under the "Connection" tab find the IP address of the instance and port on which SSH is running. 

In VS Code:
- Connect to the instance using VS Code: https://code.visualstudio.com/docs/remote/ssh#_connect-to-a-remote-host.
- Open the `/workspace` directory.
- In the terminal, run `git clone https://github.com/bill-edwards/assistant-axis.git`.
- `cd assistant_axis`
- `uv sync`
- Open `user_traits_analysis.ipynb`
- Click on the kernel selection button in the top right of the notebook; you'll shortly be prompted to "Install/Enable suggested extensions Python + Jupyter" - do so, and after this completes you'll be able to select the python version from the `.venv`.
- Run the notebook.