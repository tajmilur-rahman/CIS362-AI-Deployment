# Setting up the computing environment

## Step 1: Verify Your MacBook and Developer Prerequisites

### Check architecture and hardware
```
uname -m
sysctl -n hw.ncpu hw.memsize
```

### Install Xcode Command Line Tools if you haven't already
```
xcode-select --install
```

### Ensure Homebrew and Python 3.11+ are installed
```
brew --version
python3 --version
```

### If brew is not installed, install it from https://brew.sh
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo >> /Users/YOURUSERNAME/.zprofile
echo 'eval "$(/opt/homebrew/bin/brew shellenv zsh)"' >> /Users/YOURUSERNAME/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv zsh)"
brew help
```

### Install python 3.11 if your python version is less than that
```
brew install python@3.11
```

## Create Lab Workspace and Virtual Environment
```
cd ~/Documents
mkdir CIS362-AI-Deployment
cd CIS362-AI-Deployment
mkdir L1
cd L1
mkdir -p ai-systems-lab
cd ai-systems-lab
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
```

Whenever you open a new terminal window for this lab work, run:
```
cd ~/Documents/CIS362-AI-Deployment/L1/ai-systems-lab && source .venv/bin/activate
```

## Step3: Phase 1 - Run and Benchmark on CPU First
If you use llama.cpp, it gives you explicit control over CPU only execution. 
Ollama uses GPU acceleration automatically when available. 
Ollama can run as a background service, manages model downloads/quantization automatically, exposes a local REST/OpenAI-compatible API on localhost:11434. 
Llama.cpp uses Apple Silicon GPU acceleration by default while still letting you test CPU-only behavior when needed.
If using Ollama, to establish a CPU-only baseline on MacBook Pro, pass "--num-gpu 0" which sets GPU offload layers to 0.  

Following is how to step up and run the CPU-first and then GPU workflow using Ollama.

### Step 1: Install Ollama and Start the Service
Install Ollama via Homebrew:
```
brew install ollama
```

Start the Ollama server (either in its own Terminal tab with ollama server or as a background srevice via 'brew services start ollama' / launching the Ollama macOS app). 

To start ollama now and restart at login:
```
brew services start ollama
```

Or, if you don't want/need a background service you can just run:
```
  OLLAMA_FLASH_ATTENTION="1" OLLAMA_KV_CACHE_TYPE="q8_0" /opt/homebrew/opt/ollama/bin/ollama serve
```

Verify it is reacable:
```
ollama --version
ollama list
```

### Step 2: CPU-only baseline
1. Pull a compact model (e.g., llama3.2:3b):
```
ollama pull llama3.2:3b
```

2. Run strictly on the CPU (num_gpu 0) with verbose timing stats ("--verbose" prints load duration, prompt eval/prefill tokens/sec, and eval/decode tokens/sec):
```
ollama run llama3.2:3b --verbose
>>> /set parameter num_gpu 0
>>>Explain the difference between prefill and decode latency in LLM serving in three bullet points.
```
Run "ollama ps" in another terminal while the prompt is running. In the PROCESSOR column it should show 100% CPU.

3. Record your CPU numbers from the --verbose output(especially "prompt eval rate" and "eval rate" in tokens/sec) and note memory usage in Activity Monitor.


