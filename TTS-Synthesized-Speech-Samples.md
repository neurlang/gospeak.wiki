# Word 1 - Robot

## Synthesized

https://github.com/user-attachments/assets/c49799fe-7911-49b9-a2e4-49df7732fbc7

- 15.933155276 s models load/parsing time
- 32.184556 ms word synthesis time (CPU)
- 587 ms word duration
- 0.055 real time factor

## Ground truth

https://github.com/user-attachments/assets/30673a60-3a17-4a69-929e-053d53f2fb01

# Word 2 - Linux

## Synthesized

https://github.com/user-attachments/assets/5bcd202c-654d-47eb-a622-47178eeb1141


- 16.090922205 s models load/parsing time
- 47.960845 ms word synthesis time (CPU)
- 853 ms word duration
- 0.056 real time factor

## Ground truth

https://github.com/user-attachments/assets/4d563e1f-f852-41eb-9a91-257b213906b5

# Key take aways

- The final phone "sh" is due to bug, will be fixed
- The system is able to synthesize words from its training set
- Quality is degraded mostly due to the griffin-lim vocoder which is in use
- Quality is subjectively higher than the direct competitor system (espeak)
- Synth time (7-15 seconds) absolutely dominated by model load/parsing, the synthesis time itself was more than realtime (TODO: needs measurement)

