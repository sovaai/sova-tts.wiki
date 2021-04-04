Main page: [sova-tts-engine](https://github.com/sovaai/sova-tts-engine)

# Info
The Tacotron2 network is used as the main synthesis engine. We took its [implementation from NVIDIA](https://github.com/NVIDIA/tacotron2), added various improvements that might be found in articles, and made the code more user-friendly.

# Config explanation
To train a new model, you need to understand what the fields in the config file mean. Many of them are taken from the NVIDIA repository, and many have been added by us.

## Experiment Parameters
`device` - device on which calculations will be performed in pytorch format, e.g. 'cuda:0'  

`epochs` - number of training epochs  
`iters_per_checkpoint` - number of iterations before validation and saving the checkpoint   

`output_dir` - folder where the checkpoints and logs will be saved  
`log_dir` - subfolder inside the `output_dir`  

`checkpoint` - path to the pretrained model (optional)  
`warm_start` - if True, the parameters of the optimizer, the lr scheduler, and the layers from the parameter `ignore_laysers` will not be loaded from the checkpoint  

`seed` - just seed  
`fp16_run` - if True, calculations with fp16 accuracy will be performed where possible   

`ignore_laysers` - layers that should not be loaded from the checkpoint (only when `warm_start==True`) 
`ignore_mismatched_layers` - if True, layers from the checkpoint whose dimension differs from the layers of the same name in the model will not be loaded  

## Data Parameters  
`load_mel_from_disk` - if True, mel spectrograms will be downloaded from disk and not calculated on the go  
`audios_path` - path to the audio files folder  
`training_files` - path to the list of files for training  
`validation_files` - path to the list of files for validation  

`charset` - character set, using for text encoding (for more information, see the nlp-preprocessor documentation)   
`text_handler_cfg` - path to the text handler configuration file. If omitted, the text handler will be created based on the `charset` parameter

`mask_stress` -  Union[float, bool]. If float, the number must be in {0, 1} - the probability of masking stressed words into learning process (passing them unstressed)
`mask_phonemes` -  Union[float, bool]. If float, the number must be in {0, 1} - the probability of masking phoneme representation of words into learning process (passing them in grapheme representation; works only if phonetization module is presented in the text preprocessing)
`word_level_prob` - if True, the stress and phoneme masking will be applied to individual words, otherwise to the entire sentence.

`shuffle` - whether to shuffle the data for training  
`optimize` - if true, then the training batches will be formed from sentences that are close in length  
`len_diff` - what difference in length is acceptable for sentences in a single batch  

## Audio Parameters
## Model Parameters
## Optimization Hyperparameters
## MMI options 
## Teacher forcing control


# How to train new model