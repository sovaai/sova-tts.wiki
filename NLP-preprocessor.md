**Main page: [sova-tts-tps](https://github.com/sovaai/sova-tts-tps)**

# Info

Еhe package was created in order to construct, on a modular basis, the text processors necessary to obtain high-quality synthesized speech. At the moment, only Russian language is supported, for which the following modules are implemented:

* Е-to-Э replacement module based on [dictionary](http://dataset.sova.ai/SOVA-TTS/tps_data/e.dict)
* Е-to-Ё replacement module based on [dictionary](http://dataset.sova.ai/SOVA-TTS/tps_data/yo.dict)
* Stress setting module based on [dictionary](http://dataset.sova.ai/SOVA-TTS/tps_data/stress.dict)

The project has the potential for expansion with other modules (g2p, normalizer) and languages.

# How to use

## Modules
Let us say you need to stress words in some text. You need stress setting module (Emphasizer) to complete this task:
```python
from tps import download
from tps.data import find
from tps.modules import Emphasizer


try:
    stress_dict = find("stress.dict", raise_exception=True)
except FileNotFoundError:
    stress_dict = download("stress.dict")

emphasizer = Emphasizer("ru", (stress_dict, "plane"))
text = "Привет, мир! Смотри, как я умею ставить ударения в словах."
emphasizer.process_text(text)
```
results in
```
'Привет, м+ир! Смотри, как я ум+ею ставить удар+ения в слов+ах.'
```

Since this module is case sensitive, you get a different result if you lowercase the text:

```python
emphasizer.process_text(text.lower())
```
results in
```
'прив+ет, м+ир! смотри, как я ум+ею ставить удар+ения в слов+ах.'
```
## Handler

Let us say you need to prepare a text for transfer to the speech synthesis system. There are two options: training and inference. You need the Handler class in both cases.

### Training
### Inference

# How to add new module

# How to add new language