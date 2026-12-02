# ManimCommunity/manim-voiceover

## Metadata
- Stars: 331
- Primary language: Python
- Default branch: main
- Latest release: v0.4.0 (2026-06-14)
- License: MIT License
- Homepage: https://voiceover.manim.community/en/stable
- Fetched: 2026-12-02
- Final URL: https://github.com/ManimCommunity/manim-voiceover

## Description
Manim plugin for all things voiceover

## README
# Manim Voiceover

<p>
    <a href="https://github.com/ManimCommunity/manim-voiceover/workflows/Build/badge.svg"><img src="https://github.com/ManimCommunity/manim-voiceover/workflows/Build/badge.svg" alt="Github Actions Status"></a>
    <a href="https://pypi.org/project/manim_voiceover/"><img src="https://img.shields.io/pypi/v/manim_voiceover.svg?style=flat&logo=pypi" alt="PyPI Latest Release"></a>
    <a href="https://pepy.tech/project/manim_voiceover"><img src="https://pepy.tech/badge/manim_voiceover/month?" alt="Downloads"> </a>
    <a href="https://voiceover.manim.community/en/latest"><img src="https://readthedocs.org/projects/manim_voiceover/badge/?version=latest" alt="Documentation Status"></a>
    <a href="https://github.com/ManimCommunity/manim-voiceover/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ManimCommunity/manim-voiceover.svg?color=blue" alt="License"></a>
    <a href="https://manim.community/discord"><img src="https://dcbadge.vercel.app/api/server/qY23bthHTY?style=flat" alt="Discord"></a>
</p>

Manim Voiceover is a [Manim](https://manim.community) plugin for all things voiceover:

- Add voiceovers to Manim videos *directly in Python* without having to use a video editor.
- Record voiceovers with your microphone during rendering with a simple command line interface.
- Develop animations with auto-generated AI voices from various free and proprietary services.
- Per-word timing of animations, i.e. trigger animations at specific words in the voiceover, even for the recordings. This works thanks to [OpenAI Whisper](https://github.com/openai/whisper).

Here is a demo:

https://github.com/user-attachments/assets/12fa2621-a120-4ff4-9976-57d6d2bf1371

Currently supported TTS services (aside from the CLI that allows you to records your own voice):

- [Gemini Text to Speech](https://ai.google.dev/gemini-api/docs/speech-generation) (Recommended for AI voices)
- [Azure Text to Speech](https://azure.microsoft.com/en-us/services/cognitive-services/text-to-speech/)
- [gTTS](https://github.com/pndurette/gTTS/)
- [pyttsx3](https://github.com/nateshmbhat/pyttsx3)

[Check out the documentation for more details.](https://voiceover.manim.community/)

## Installation

[Installation instructions in Manim Voiceover docs.](https://voiceover.manim.community/en/latest/installation.html)

## Get started

[Check out the docs to get started with Manim Voiceover.](https://voiceover.manim.community/en/latest/quickstart.html)

## Examples

[Check out the example gallery to get inspired.](https://voiceover.manim.community/en/latest/examples.html)

## Translate

Manim Voiceover can use machine translation services like [DeepL](https://www.deepl.com/) to translate voiceovers into other languages. [Check out the docs for more details.](https://voiceover.manim.community/en/latest/translate.html)

## Docs

### Repo activity (from `gh repo view`)
Forks: 86. Last push (`pushedAt`): 2026-06-15.

### AGENTS.md
# AGENTS.md

These instructions apply to this repository.

- Keep generated changes small and reviewable by maintainers.
- When applying Slophammer standards, follow the upstream agent entrypoint:
  https://github.com/osolmaz/slophammer/blob/main/docs/AGENT_ENTRYPOINT.md
- Preserve the public package API unless the change is explicitly scoped as breaking.
- Add or update tests when changing behavior.
- Source code lives under `src/manim_voiceover`.
- Run `uv run ruff format --check .`, `uv run ruff check .`, `uv run ty check src/manim_voiceover`, `uv run mypy`, `uv run pytest --cov=manim_voiceover --cov-fail-under=85`, `uvx slophammer-py@0.3.0 dry .`, `uv run mutmut run`, `uv run python scripts/check_mutmut_results.py`, `uv run pip-audit`, `uvx slophammer-py@0.3.0 check .`, and `uvx slophammer-py@0.3.0 check . --execute` before submitting a change.
- Public functions and meaningful helpers must stay annotated and pass Ruff `ANN`, ty, and strict mypy.
- Keep `Any`, casts, and import ignores isolated to external-library boundaries with a clear reason.
- Use the existing project style and avoid unrelated formatting churn.

### docs/source/ listing
`_static/`, `_templates/`, `api.rst`, `conf.py`, `examples.rst`, `index.rst`, `installation.rst`, `quickstart.rst`, `robots.txt`, `services.rst`, `translate.rst`

### docs/source/quickstart.rst
==========
Quickstart
==========

.. py:currentmodule:: manim_voiceover

Before proceeding, install Manim Voiceover and make sure it's running properly by following the steps in :doc:`installation`.

Basic Usage
***********

To use Manim Voiceover, you simply import the :py:class:`VoiceoverScene`
class from the plugin

.. code:: py

   from manim_voiceover import VoiceoverScene

Make your scene inherit from :py:class:`VoiceoverScene`:

.. code:: py

   class MyAwesomeScene(VoiceoverScene):
       def construct(self):
           ...

You can also inherit from multiple scene classes:

.. code:: py

   from manim.scene.moving_camera_scene import MovingCameraScene

   class MyAwesomeScene(MovingCameraScene, VoiceoverScene):
       def construct(self):
           ...

This should work as long as the variables or methods of parent classes do not collide.

Manim Voiceover can use various text-to-speech engines, some
proprietary and some free. For generated AI voices, the recommended
starting point is Gemini text-to-speech. It requires an internet
connection and a Gemini API key or Google Cloud Application Default
Credentials.

.. code:: py

   from manim_voiceover import VoiceoverScene
   from manim_voiceover.services.gemini import GeminiService

   class MyAwesomeScene(VoiceoverScene):
       def construct(self):
           self.set_speech_service(GeminiService(voice="Kore"))

The logic for adding a voiceover is pretty simple. Wrap the animation
inside a ``with`` block that calls ``self.voiceover()``:

.. code:: py

   with self.voiceover(text="This circle is drawn as I speak.") as tracker:
       ... # animate whatever needs to be animated here

Manim will animate whatever is inside that with block. If the voiceover
hasn't finished by the end of the animation, Manim will wait
until it finishes. Furthermore, you can use the ``tracker`` object for getting
the total or remaining duration of the voiceover programmatically, which
gives you finer control over the scene:

.. code:: py

   with self.voiceover(text="This circle is drawn as I speak.") as tracker:
       self.play(Create(circle), run_time=tracker.duration)

.. tip::
    Using with-blocks allows you to chain sentences back to back and results in code that is easier to read, since voiceover calls are practically comments.


The ``text`` argument is automatically reused for video subcaptions. Alternatively, you can supply a custom subcaption:

.. code:: py

   with self.voiceover(
       text="This circle is drawn as I speak.",
       subcaption="What a cute circle! :)"
   ) as tracker:
       self.play(Create(circle))

See :doc:`examples` and the `examples directory <https://github.com/ManimCommunity/manim-voiceover/blob/main/examples>`__
for more examples. We recommend starting with the `Gemini demo
example <https://github.com/ManimCommunity/manim-voiceover/blob/main/examples/voiceover-demo.py>`__.

Bookmarks
*********

One of the most important features of Manim Voiceover is bookmarks.
Bookmarks allow you to trigger an animation at a specific word in the voiceover.

.. video:: https://user-images.githubusercontent.com/2453968/201714175-ea5e7e46-9b33-40de-a4c1-ecc7bf55e42b.mp4
   :width: 100%

With bookmarks, you can time your animations much more precisely. See the `bookmark example <https://github.com/ManimCommunity/manim-voiceover/blob/main/examples/bookmark-example.py>`__ and `Approximating Tau <https://github.com/ManimCommunity/manim-voiceover/blob/main/examples/approximating-tau.py>`__ for more examples.

Record your own voiceover
*************************

Manim Voiceover can record your voiceover directly from the command line. We recommend the following workflow:

1. Develop your animation with one of the text-to-speech engines, e.g. :py:class:`services.gemini.GeminiService`:

.. code:: py

   from manim_voiceover import VoiceoverScene
   from manim_voiceover.services.gemini import GeminiService

   class MyAwesomeScene(VoiceoverScene):
       def construct(self):
           self.set_speech_service(GeminiService(voice="Kore"))

           with self.voiceover(text="This circle is drawn as I speak.") as tracker:
               self.play(Create(circle))


2. When you're happy with the animation, switch the service with :py:class:`services.recorder.RecorderService` to record your own voiceover:

.. code:: py

   from manim_voiceover import VoiceoverScene
   # from manim_voiceover.services.gemini import GeminiService
   from manim_voiceover.services.recorder import RecorderService

   class MyAwesomeScene(VoiceoverScene):
       def construct(self):
           # self.set_speech_service(GeminiService(voice="Kore"))
           self.set_speech_service(RecorderService())

           with self.voiceover(text="This circle is drawn as I speak.") as tracker:
               self.play(Create(circle))

3. Render the scene the same way you would normally do:

.. code:: sh

   manim -pql my_awesome_scene.py --disable_caching

This will instruct you in the terminal step by step what to do to record your voiceover.


Generate voiceovers in a different language
*******************************************

Each speech service supports a different set of options, and some of them
support multiple languages. You can learn about these options in the
:ref:`api-speech-services` section in the API reference.

For example, :py:class:`services.gtts.GTTSService`
supports all the languages supported by Google Translate, which you
can find `here <https://cloud.google.com/translate/docs/languages>`__.
The `gTTS example <https://github.com/ManimCommunity/manim-voiceover/blob/main/examples/gtts-example.py>`__
implements the same scene in English and Vietnamese as a demonstration.

If you can't find a good text-to-speech engine for your language, you can directly
record your own voiceover using :py:class:`services.recorder.RecorderService`.

### docs/source/installation.rst (first part)
Installation
============

Install Manim Voiceover from PyPI with the extras ``gemini`` and ``gtts``:

.. code:: sh

   pip install --upgrade "manim-voiceover[gemini,gtts]"

Check whether your installation works correctly:

.. code:: sh

   wget https://github.com/ManimCommunity/manim-voiceover/raw/main/examples/gtts-example.py
   manim -pql gtts-example.py --disable_caching

.. important::
   Manim needs to be called with the ``--disable_caching`` flag due to a `bug <https://github.com/ManimCommunity/manim/pull/907>`__.
   Don't forget to include it every time you render.

`The example above <https://github.com/ManimCommunity/manim-voiceover/blob/main/examples/gtts-example.py>`__ uses
`gTTS <https://github.com/pndurette/gTTS/>`__ which calls the Google
Translate API and therefore needs an internet connection to work. If it
throws an error, there might be a problem with your internet connection
or the Google Translate API.

Extras
~~~~~~

Manim Voiceover does not install all dependencies by default. It will detect on the fly which packages are missing and will ask for your permission to install them, so you don't have to worry about installing them manually.

If you want to install all of the dependencies, use the ``all`` extra:

.. code:: sh

   pip install --upgrade "manim-voiceover[all]"


You can see other extras in the `pyproject.toml <https://github.com/ManimCommunity/manim-voiceover/blob/main/pyproject.toml>`__ file.

Installing PortAudio
~~~~~~~~~~~~~~~~~~~~

### pyproject.toml (excerpt)
```toml
[project]
name = "manim-voiceover"
version = "0.4.0"
description = "Manim plugin for all things voiceover"
requires-python = ">=3.11"
license = "MIT"
classifiers include "Development Status :: 3 - Alpha"
dependencies = ["manim", "sox>=1.4.1,<2", "python-dotenv>=1.2.2,<2", "mutagen>=1.46.0,<2", "pydub>=0.25.1,<0.26", "pip>=26.1.2", "pydantic>=2.10,<3", "python-slugify>=8.0.1,<9"]

[project.optional-dependencies]
azure = ["azure-cognitiveservices-speech>=1.24.0,<2"]
gtts = ["gTTS>=2.2.4,<3"]
openai = ["openai>=1.6.1,<2"]
pyttsx3 = ["pyttsx3>=2.90,<3"]
recorder = ["PyAudio>=0.2.12,<0.3", "pynput>=1.7.6,<2"]
translate = ["deepl>=1.12.0,<2"]
elevenlabs = ["elevenlabs>=0.2.27,<0.3"]
gemini = ["google-genai>=1.0,<3"]
transcribe = ["openai-whisper>=20230314", "stable-ts>=2.6.2,<3"]
all = [all of the above]
```

### src/manim_voiceover/voiceover_scene.py (excerpt)
`VoiceoverScene(Scene)` with attributes `speech_service: SpeechService`, `current_tracker`, `create_subcaption`, `create_script`; method `set_speech_service(speech_service, create_subcaption=True)` ("should be called before adding any voiceover to the scene"; subcaptions disabled if `config.save_last_frame`); method `add_voiceover_text(text, subcaption=None, max_subcaption_len=70, subcaption_buff=0.1, **kwargs) -> VoiceoverTracker`.

## Top-level structure
- `.github/` — CI workflows (boilerplate, skipped)
- `AGENTS.md` — agent instructions for contributors (small reviewable changes, preserve public API, ruff/ty/mypy/pytest/mutmut/pip-audit/slophammer checks)
- `CODEOWNERS`, `LICENSE`, `README.md`, `.readthedocs.yml`, `.gitignore`
- `docs/` — Sphinx docs source (`docs/source/`: quickstart, installation, services, translate, examples, api)
- `docs-unchecked/` — contains `2026-06-15-code-smells.md`
- `examples/` — example scenes: `approximating-tau.py`, `azure-example.py`, `bookmark-example.py`, `elevenlabs-example.py`, `gtts-example.py`, `openai-example.py`, `pyttsx3-example.py`, `quadratic-formula-arabic.py`, `recorder-example.py`, `voiceover-demo.py`, and a `translation-example/` directory
- `pyproject.toml`, `uv.lock`, `ty.toml`, `slophammer.yml` — packaging and quality-tooling config
- `scripts/` — `check_mutmut_results.py`
- `src/manim_voiceover/` — package source: `voiceover_scene.py`, `tracker.py`, `helper.py`, `modify_audio.py`, `defaults.py`, `_typing.py`, `py.typed`, `services/` (`base.py`, `azure.py`, `cache.py`, `elevenlabs.py`, `gemini.py`, `gtts.py`, `openai.py`, `pyttsx3.py`, `recorder/`, `stitcher.py`), `translate/`
- `tests/` — unit and behavior tests (service adapters/contracts, recorder, translation CLI, example rendering, mutation contracts)
