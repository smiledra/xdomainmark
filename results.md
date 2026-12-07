---
layout: default
title: "Detailed Results"
permalink: /results/
---

# Detailed Results

## Main Results

AudioSet results on 200 randomly sampled 10-second clips (48 kHz stereo) from a held-out test set, evaluating detection and attribution under the listed transformations. The sampled data contains a variety of audio categories including speech, music, and environmental sounds.

<table class="results-table" id="main-results-table">
  <thead>
    <tr>
      <th></th>
      <th colspan="2">AudioSeal</th>
      <th colspan="2">XAttnMark</th>
      <th colspan="2">DolbyMark (ours)</th>
    </tr>
    <tr>
      <th>Transformation</th>
      <th>Detection</th>
      <th>Attribution</th>
      <th>Detection</th>
      <th>Attribution</th>
      <th>Detection</th>
      <th>Attribution</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Identity</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.8 (0.1)</td>
      <td>98.2 (0.7) <span class="metric-detail">[99.0/2.5]</span></td>
      <td>91.0 (0.5)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>AAC</td>
      <td>97.0 (0.9) <span class="metric-detail">[94.5/0.5]</span></td>
      <td>50.2 (0.7)</td>
      <td>98.2 (0.7) <span class="metric-detail">[100.0/3.5]</span></td>
      <td>48.6 (0.7)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>96.2 (2.0)</td>
    </tr>
    <tr>
      <td>MP3</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.8 (0.0)</td>
      <td>98.2 (0.3) <span class="metric-detail">[99.0/2.5]</span></td>
      <td>91.0 (0.2)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>96.6 (0.7)</td>
    </tr>
    <tr>
      <td>Encodec</td>
      <td>98.0 (0.7) <span class="metric-detail">[98.0/2.0]</span></td>
      <td>95.1 (0.6)</td>
      <td>92.8 (1.3) <span class="metric-detail">[89.5/4.0]</span></td>
      <td>89.0 (0.7)</td>
      <td>95.0 (3.5) <span class="metric-detail">[90.0/0.0]</span></td>
      <td>64.4 (3.5)</td>
    </tr>
    <tr>
      <td>RandomNoise</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.8 (0.1)</td>
      <td>98.2 (0.7) <span class="metric-detail">[99.0/2.5]</span></td>
      <td>91.0 (0.5)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>PinkNoise</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.8 (0.1)</td>
      <td>90.2 (1.5) <span class="metric-detail">[84.5/4.0]</span></td>
      <td>88.6 (0.6)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>VolumeChange</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.8 (0.1)</td>
      <td>98.0 (0.5) <span class="metric-detail">[99.2/3.2]</span></td>
      <td>90.5 (0.4)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>EchoEffect</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.4 (0.1)</td>
      <td>98.2 (0.5) <span class="metric-detail">[99.2/2.8]</span></td>
      <td>87.4 (0.4)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>SmoothEffect</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>98.3 (0.2)</td>
      <td>98.5 (0.4) <span class="metric-detail">[99.0/2.0]</span></td>
      <td>89.6 (0.3)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>LowpassFilter</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.8 (0.1)</td>
      <td>98.2 (0.7) <span class="metric-detail">[99.0/2.5]</span></td>
      <td>90.8 (0.5)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>98.1 (0.8)</td>
    </tr>
    <tr>
      <td>HighpassFilter</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.7 (0.2)</td>
      <td>50.7 (2.5) <span class="metric-detail">[65.5/64.0]</span></td>
      <td>50.5 (0.9)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>BandpassFilter</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.7 (0.1)</td>
      <td>51.0 (2.5) <span class="metric-detail">[22.5/20.5]</span></td>
      <td>50.3 (0.9)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>Resample</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.8 (0.1)</td>
      <td>98.2 (0.5) <span class="metric-detail">[99.0/2.5]</span></td>
      <td>91.0 (0.3)</td>
      <td>98.8 (1.2) <span class="metric-detail">[97.5/0.0]</span></td>
      <td>96.9 (0.9)</td>
    </tr>
    <tr>
      <td>SpeedAdjust</td>
      <td>59.6 (1.2) <span class="metric-detail">[60.4/41.2]</span></td>
      <td>51.3 (0.5)</td>
      <td>98.4 (0.3) <span class="metric-detail">[99.5/2.8]</span></td>
      <td>52.3 (0.4)</td>
      <td>68.1 (3.7) <span class="metric-detail">[95.0/58.8]</span></td>
      <td>52.3 (1.4)</td>
    </tr>
    <tr>
      <td>PitchShift</td>
      <td>59.9 (1.2) <span class="metric-detail">[61.4/41.5]</span></td>
      <td>51.5 (0.5)</td>
      <td>94.6 (0.6) <span class="metric-detail">[95.9/6.8]</span></td>
      <td>52.3 (0.7)</td>
      <td>91.9 (0.7) <span class="metric-detail">[87.9/4.0]</span></td>
      <td>47.0 (0.4)</td>
    </tr>
    <tr>
      <td>Crop</td>
      <td>96.4 (0.4) <span class="metric-detail">[93.3/0.5]</span></td>
      <td>71.4 (0.7)</td>
      <td>98.2 (0.3) <span class="metric-detail">[99.0/2.5]</span></td>
      <td>90.1 (0.2)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>97.8 (0.5)</td>
    </tr>
    <tr>
      <td>VocoderAttack</td>
      <td>64.0 (2.4) <span class="metric-detail">[70.0/42.0]</span></td>
      <td>52.7 (0.9)</td>
      <td>66.8 (2.4) <span class="metric-detail">[66.5/33.0]</span></td>
      <td>48.5 (0.9)</td>
      <td>95.0 (3.5) <span class="metric-detail">[90.0/0.0]</span></td>
      <td>88.8 (3.5)</td>
    </tr>
    <tr>
      <td>Average</td>
      <td>92.6 (3.7) <span class="metric-detail">[92.8/7.5]</span></td>
      <td>86.3 (5.1)</td>
      <td>89.8 (4.0) <span class="metric-detail">[89.1/9.5]</span></td>
      <td>76.0 (4.7)</td>
      <td><strong>97.0 (1.9) <span class="metric-detail">[97.7/3.7]</span></strong></td>
      <td><strong>90.5 (4.3)</strong></td>
    </tr>
  </tbody>
</table>

## MUSDB

MUSDB18 results on 20 mixed songs (44.1 kHz stereo) from the test set, probing long-form music watermarking under the listed transformations. This setting is particularly challenging, as the 44.1 kHz sample rate differs from the native sample rate of all evaluated models and requires downsampling our model from its native 48 kHz.

<table class="results-table" id="musdb-results-table">
  <thead>
    <tr>
      <th></th>
      <th colspan="2">AudioSeal</th>
      <th colspan="2">XAttnMark</th>
      <th colspan="2">DolbyMark (ours)</th>
    </tr>
    <tr>
      <th>Transformation</th>
      <th>Detection</th>
      <th>Attribution</th>
      <th>Detection</th>
      <th>Attribution</th>
      <th>Detection</th>
      <th>Attribution</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Identity</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>88.1 (2.1)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>AAC</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>66.9 (2.4)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>44.1 (2.5)</td>
      <td>80.0 (6.4) <span class="metric-detail">[90.0/30.0]</span></td>
      <td>65.6 (3.1)</td>
    </tr>
    <tr>
      <td>MP3</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>87.8 (1.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>Encodec</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.4 (0.4)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>89.4 (1.9)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>67.8 (2.3)</td>
    </tr>
    <tr>
      <td>RandomNoise</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>88.1 (2.1)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>PinkNoise</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>87.5 (2.1)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>VolumeChange</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>87.8 (1.5)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>EchoEffect</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.4 (0.3)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>87.2 (1.4)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>SmoothEffect</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.3 (0.3)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>88.4 (1.2)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>97.0 (0.6)</td>
    </tr>
    <tr>
      <td>LowpassFilter</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>88.1 (2.1)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>HighpassFilter</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
      <td>52.5 (8.0) <span class="metric-detail">[40.0/35.0]</span></td>
      <td>46.6 (3.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>BandpassFilter</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
      <td>55.0 (8.0) <span class="metric-detail">[50.0/40.0]</span></td>
      <td>46.6 (3.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>Resample</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>88.1 (1.5)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>97.8 (0.5)</td>
    </tr>
    <tr>
      <td>SpeedAdjust</td>
      <td>68.1 (3.7) <span class="metric-detail">[73.8/37.5]</span></td>
      <td>49.3 (1.3)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>48.1 (1.5)</td>
      <td>57.5 (3.9) <span class="metric-detail">[60.0/45.0]</span></td>
      <td>50.1 (1.5)</td>
    </tr>
    <tr>
      <td>PitchShift</td>
      <td>62.5 (3.8) <span class="metric-detail">[45.0/20.0]</span></td>
      <td>50.8 (1.4)</td>
      <td>96.9 (1.4) <span class="metric-detail">[98.8/5.0]</span></td>
      <td>54.5 (1.8)</td>
      <td>96.2 (1.5) <span class="metric-detail">[97.5/5.0]</span></td>
      <td>48.5 (1.4)</td>
    </tr>
    <tr>
      <td>Crop</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>70.2 (2.6)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>87.6 (0.7)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>96.8 (0.6)</td>
    </tr>
    <tr>
      <td>VocoderAttack</td>
      <td>62.5 (7.8) <span class="metric-detail">[85.0/60.0]</span></td>
      <td>55.0 (3.0)</td>
      <td>75.0 (6.9) <span class="metric-detail">[85.0/35.0]</span></td>
      <td>45.9 (3.3)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>Average</td>
      <td>93.7 (3.4) <span class="metric-detail">[94.3/6.9]</span></td>
      <td>87.7 (4.9)</td>
      <td>92.9 (3.9) <span class="metric-detail">[92.6/6.8]</span></td>
      <td>73.8 (4.9)</td>
      <td><strong>96.1 (2.7) <span class="metric-detail">[96.9/4.7]</span></strong></td>
      <td><strong>89.6 (4.5)</strong></td>
    </tr>
  </tbody>
</table>

## Additional Metrics

We provide additional statistical metrics for the above benchmark to provide additional analysis beyond the main results. They were not included in the paper due to space constraints.

Each model cell reports, in order: ROC AUC / exact-message accuracy / TPR at or below 1% FPR (achieved FPR) / TPR at or below 0.1% FPR (achieved FPR). All values are percentages. For example, `92.0 (0.500)` means a TPR of 92.0% at an achieved FPR of 0.500%. Average rows are unweighted averages across transformations.

### AudioSet

<table class="results-table" id="audioset-additional-metrics-table">
  <thead>
    <tr>
      <th>Transformation</th>
      <th>AudioSeal</th>
      <th>XAttnMark</th>
      <th>DolbyMark (ours)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Identity</td>
      <td>100.0 / 96.5 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>99.9 / 21.5 / 94.0 (0.500) / 93.0 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>AAC</td>
      <td>99.7 / 0.0 / 95.0 (1.000) / 91.5 (0.000)</td>
      <td>99.8 / 0.0 / 90.5 (0.500) / 89.5 (0.000)</td>
      <td>100.0 / 80.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>MP3</td>
      <td>100.0 / 96.5 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>99.8 / 21.1 / 94.0 (0.500) / 92.5 (0.000)</td>
      <td>100.0 / 73.8 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>Encodec</td>
      <td>99.7 / 62.5 / 96.0 (1.000) / 93.5 (0.000)</td>
      <td>97.2 / 17.5 / 62.0 (1.000) / 37.5 (0.000)</td>
      <td>95.5 / 0.0 / 90.0 (0.000) / 90.0 (0.000)</td>
    </tr>
    <tr>
      <td>RandomNoise</td>
      <td>100.0 / 96.5 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>99.9 / 21.5 / 94.0 (0.500) / 93.0 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>PinkNoise</td>
      <td>100.0 / 96.5 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>96.2 / 17.5 / 78.5 (1.000) / 66.0 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>VolumeChange</td>
      <td>100.0 / 96.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>99.8 / 20.5 / 93.0 (0.750) / 91.8 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>EchoEffect</td>
      <td>100.0 / 92.5 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>99.8 / 10.5 / 93.8 (0.500) / 88.8 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>SmoothEffect</td>
      <td>100.0 / 84.7 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>99.9 / 16.7 / 96.5 (1.000) / 90.8 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>LowpassFilter</td>
      <td>100.0 / 96.5 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>99.9 / 21.5 / 94.0 (0.500) / 93.0 (0.000)</td>
      <td>100.0 / 75.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>HighpassFilter</td>
      <td>100.0 / 97.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>50.4 / 0.0 / 1.0 (1.000) / 0.5 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>BandpassFilter</td>
      <td>100.0 / 96.5 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>50.4 / 0.0 / 1.0 (0.500) / 0.5 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>Resample</td>
      <td>100.0 / 96.5 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>99.9 / 21.5 / 94.0 (0.500) / 93.0 (0.000)</td>
      <td>99.9 / 67.5 / 97.5 (0.000) / 97.5 (0.000)</td>
    </tr>
    <tr>
      <td>SpeedAdjust</td>
      <td>63.1 / 0.0 / 5.5 (1.000) / 0.9 (0.000)</td>
      <td>99.8 / 0.0 / 92.2 (1.000) / 86.2 (0.000)</td>
      <td>70.7 / 0.0 / 1.2 (0.000) / 1.2 (0.000)</td>
    </tr>
    <tr>
      <td>PitchShift</td>
      <td>61.8 / 0.0 / 3.0 (0.875) / 0.0 (0.000)</td>
      <td>98.5 / 0.6 / 64.9 (1.000) / 45.2 (0.000)</td>
      <td>95.7 / 0.0 / 81.5 (0.875) / 73.5 (0.000)</td>
    </tr>
    <tr>
      <td>Crop</td>
      <td>99.2 / 28.2 / 93.5 (0.917) / 92.4 (0.083)</td>
      <td>99.9 / 18.2 / 93.8 (1.000) / 92.5 (0.083)</td>
      <td>100.0 / 84.2 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>VocoderAttack</td>
      <td>64.6 / 0.0 / 3.5 (0.500) / 0.5 (0.000)</td>
      <td>66.9 / 0.0 / 11.0 (1.000) / 6.0 (0.000)</td>
      <td>96.0 / 55.0 / 90.0 (0.000) / 90.0 (0.000)</td>
    </tr>
    <tr>
      <td><strong>Average</strong></td>
      <td>93.4 / 66.8 / 82.1 (0.311) / 81.1 (0.005)</td>
      <td>91.6 / 12.3 / 73.4 (0.750) / 68.2 (0.005)</td>
      <td>97.5 / 72.7 / 91.8 (0.051) / 91.3 (0.000)</td>
    </tr>
  </tbody>
</table>

### MUSDB

<table class="results-table" id="musdb-additional-metrics-table">
  <thead>
    <tr>
      <th>Transformation</th>
      <th>AudioSeal</th>
      <th>XAttnMark</th>
      <th>DolbyMark (ours)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Identity</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 15.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>AAC</td>
      <td>100.0 / 0.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 0.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>83.5 / 0.0 / 5.0 (0.000) / 5.0 (0.000)</td>
    </tr>
    <tr>
      <td>MP3</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 15.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>Encodec</td>
      <td>100.0 / 90.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 20.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 0.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>RandomNoise</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 15.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>PinkNoise</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 15.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>VolumeChange</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 15.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>EchoEffect</td>
      <td>100.0 / 90.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 10.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>SmoothEffect</td>
      <td>100.0 / 90.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 10.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 65.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>LowpassFilter</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 15.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>HighpassFilter</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>52.2 / 0.0 / 5.0 (0.000) / 5.0 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>BandpassFilter</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>53.0 / 0.0 / 5.0 (0.000) / 5.0 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>Resample</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 15.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 65.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>SpeedAdjust</td>
      <td>66.0 / 0.0 / 7.5 (0.000) / 7.5 (0.000)</td>
      <td>100.0 / 0.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>55.1 / 0.0 / 2.5 (0.000) / 2.5 (0.000)</td>
    </tr>
    <tr>
      <td>PitchShift</td>
      <td>62.3 / 0.0 / 13.8 (0.000) / 13.8 (0.000)</td>
      <td>99.7 / 0.0 / 90.0 (0.000) / 90.0 (0.000)</td>
      <td>98.8 / 0.0 / 71.2 (0.000) / 71.2 (0.000)</td>
    </tr>
    <tr>
      <td>Crop</td>
      <td>100.0 / 31.7 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 10.0 / 100.0 (0.000) / 100.0 (0.000)</td>
      <td>100.0 / 71.7 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td>VocoderAttack</td>
      <td>61.5 / 0.0 / 10.0 (0.000) / 10.0 (0.000)</td>
      <td>71.2 / 0.0 / 10.0 (0.000) / 10.0 (0.000)</td>
      <td>100.0 / 100.0 / 100.0 (0.000) / 100.0 (0.000)</td>
    </tr>
    <tr>
      <td><strong>Average</strong></td>
      <td>93.5 / 70.7 / 84.2 (0.000) / 84.2 (0.000)</td>
      <td>92.7 / 9.1 / 82.9 (0.000) / 82.9 (0.000)</td>
      <td>96.3 / 70.7 / 87.0 (0.000) / 87.0 (0.000)</td>
    </tr>
  </tbody>
</table>

## Transformation Parameters

The transformations align to AudioSeal and XAttnMark for the selection and parameterization, with the sample rate adapted to the test set's original sample rate whenever relevant. Additionally, cropping and vocoder attacks are added. The full list of parameterizations are specified below.

- **Identity:** No transformation is applied.
- **AAC:** AAC compression at 128 kbps.
- **MP3:** MP3 compression at 128 kbps.
- **EnCodec:** Neural codec compression using 16 codebooks (`n_q=16`), with audio resampled through 24 kHz.
- **RandomNoise:** Additive Gaussian noise with standard deviation 0.001.
- **PinkNoise:** Additive pink noise with standard deviation 0.01.
- **VolumeChange:** Scale the waveform by -20% or +20%, corresponding to multiplicative factors of 0.8 and 1.2.
- **EchoEffect:** Add a delayed copy of the audio with delay and volume sampled between 0.1 and 0.5.
- **SmoothEffect:** Applies moving average smoothing with deterministic windows of 2-10.
- **LowpassFilter:** Remove frequencies above 5 kHz.
- **HighpassFilter:** Remove frequencies below 500 Hz.
- **BandpassFilter:** Retain frequencies between 300 Hz and 8 kHz.
- **Resample:** Resample to an intermediate rate, and return to the original sample rate. The test includes two intermediate sample rates, 96 kHz and 16 kHz, where the results were aggregated.
- **SpeedAdjust:** Change playback speed using randomized factors in [0.9, 1.1].
- **PitchShift:** Shift pitch by -2, -1, +1, or +2 semitones.
- **Crop:** Randomly remove $x\in[1, 400]$ samples from the beginning of the audio signal and zero-pad at the end
- **VocoderAttack:** Convert the audio to magnitude spectrogram, and then reconstruct the waveform using the HiFT vocoder
