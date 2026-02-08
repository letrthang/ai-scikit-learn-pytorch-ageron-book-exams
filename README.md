# ai-scikit-learn-pytorch-ageron-book-exams

### Original repo:

[https://github.com/ageron/handson-mlp](https://github.com/ageron/handson-mlp)

## MacOS IntelliJ setup prefer venv folder name as `.venv`


# List available versions
pyenv install --list

# Install specific version(s)
pyenv install 3.13.11

# Set global default
pyenv global 3.13.11

# Set local Python version for this directory (optional)
pyenv local 3.13.11

# Verify
python --version

# Create virtual environment
rm -rf .venv  
python -m venv .venv

# Activate
source .venv/bin/activate

# installs all the packages listed in your requirements.txt file
pip install -r requirements.txt

# Install packages
pip install requests pandas

# This exports all installed packages in your current environment.
pip freeze > requirements.txt

# Deactivate when done
deactivate