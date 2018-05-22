# Set up your own fork of `openbird`:

- `git clone <your fork>` into a nice directory, e.g. directory, e.g. `~/Repositories`
- If the data you need aren't already saved on the laptop, put them in an accessible place
- Get all of the necessary packages:

      $ sudo apt-get install libsamplerate0 libsamplerate0-dev
      $ sudo $(which pip) install git+https://github.com/gregorias/samplerate

  While inside the repo dir, e.g. `~/Repositories/openbird`:

      $ sudo $(which pip) install -r requirements.txt
- Obviously need to have mongo running...
