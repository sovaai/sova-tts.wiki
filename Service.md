# Deploying service
See [readme](https://github.com/sovaai/sova-tts#readme) on the main page.

# New tacotron voice (based on [sova-tts-engine](https://github.com/sovaai/sova-tts-engine))
If your goal is to train your own voice model and add it to the service, then you will need to follow these steps:

1. Train a new tacotron model, following this [instruction](https://github.com/sovaai/sova-tts/wiki/Engine#info)
2. Add a section for a new voice in the [config](https://github.com/sovaai/sova-tts/blob/master/config.yaml) file. For example, you can copy the config for Ruslan and change the path to the [checkpoint](https://github.com/sovaai/sova-tts/blob/master/config.yaml#L51). To reduce its size, you can manually discard all fields from the checkpoint file, except for "state_dict" and "hparams", using the code below:
```python
import torch

def cut_checkpoint(checkpoint_path, new_checkpoint_path):
    checkpoint_dict = torch.load(checkpoint_path, map_location="cpu")

    torch.save(
        {
            "state_dict": checkpoint_dict["state_dict"],
            "hparams": checkpoint_dict["hparams"]
        },
        new_checkpoint_path
    )
```
3. Organize model loading in file [models.py](https://github.com/sovaai/sova-tts/blob/master/models.py)
4. Launch the service

# New backend
TBA
