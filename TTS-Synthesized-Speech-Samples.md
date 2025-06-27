# Sentence 1 - Japanese sentence

### 純子さんやイヤー温泉まで運転してくださった、おじさまにもくれぐれもよろしくお礼をお伝えください。

## Synthesized v0.0.4


https://github.com/user-attachments/assets/de71a2c5-1102-4f90-9f56-f433fb81ab89



## Ground truth

https://github.com/user-attachments/assets/a84d3494-3f00-49b1-85f7-c838278b7ee8



# Word 1 - Robot

## Synthesized v0.0.4


https://github.com/user-attachments/assets/6adb3cc7-326b-477f-841a-754f08ed0cee




## Synthesized v0.0.3


https://github.com/user-attachments/assets/357b093f-7d24-48ee-b127-36e257002ee0



## Synthesized v0.0.2

https://github.com/user-attachments/assets/fded40bf-9fc1-452b-b7ad-1ae65ac56c5a


- 8.831913208 s load/parsing time (CPU)
- 29.188835 ms word synthesis time (CPU)
- 587 ms word duration
- 0.050 real time factor

## Synthesized v0.0.1

https://github.com/user-attachments/assets/c49799fe-7911-49b9-a2e4-49df7732fbc7

- 15.933155276 s models load/parsing time (CPU)
- 32.184556 ms word synthesis time (CPU)
- 587 ms word duration
- 0.055 real time factor

## Ground truth

https://github.com/user-attachments/assets/30673a60-3a17-4a69-929e-053d53f2fb01

# Word 2 - Linux

## Synthesized v0.0.4

https://github.com/user-attachments/assets/550ebeff-0fd8-4e1c-a677-676c8df9fc5a

## Synthesized v0.0.3

https://github.com/user-attachments/assets/b4c32fab-95fc-4c1a-8ee3-47e6870853d3

## Synthesized v0.0.2

https://github.com/user-attachments/assets/62379041-e6d9-4f85-b8d9-67cd3770c75e

- 7.624449692 s models load/parsing time (CPU)
- 14.157522 ms word synthesis time (CPU)
- 779 ms word duration
- 0.017 real time factor

## Synthesized v0.0.1

https://github.com/user-attachments/assets/5bcd202c-654d-47eb-a622-47178eeb1141

- 16.090922205 s models load/parsing time (CPU)
- 47.960845 ms word synthesis time (CPU)
- 853 ms word duration
- 0.056 real time factor

## Ground truth

https://github.com/user-attachments/assets/4d563e1f-f852-41eb-9a91-257b213906b5

# Key take aways

# v0.0.2

- The final phone "sh" is fixed
- The system is able to synthesize words from its training set
- Quality is slightly degraded, due to K-means only
- Quality is subjectively higher than competitor systems
- Synth time (8-9 seconds) absolutely dominated by model load/parsing, the synthesis time itself was 20x - 58x faster than realtime

# v0.0.1

- The final phone "sh" is due to bug, will be fixed
- The system is able to synthesize words from its training set
- Quality is degraded mostly due to the griffin-lim vocoder which is in use
- Quality is subjectively higher than the direct competitor system (espeak)
- Synth time (7-15 seconds) absolutely dominated by model load/parsing, the synthesis time itself was more than realtime (TODO: needs measurement)

