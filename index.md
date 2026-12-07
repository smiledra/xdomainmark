---
layout: default
title: "CROSS-DOMAIN AUDIO WATERMARKING FOR REAL-WORLD APPLICATIONS"
---

# CROSS-DOMAIN AUDIO WATERMARKING FOR REAL-WORLD APPLICATIONS

<p class="authors">
	Ruolan Leslie Famularo &nbsp;&nbsp;
	Jianbo Ma<sup class="author-note">*</sup> &nbsp;&nbsp;
	Andrea Fanelli
</p>

<p class="affiliation">
	ATG, Dolby Laboratories
</p>

## Abstract

Audio content provenance calls for watermarks that survive common edits while remaining imperceptible in high-fidelity audio. Existing models are vulnerable to alignment-shifting cropping transforms and neural resynthesis such as neural vocoders. In this paper, we propose XDomainMark, where we introduce a cross-domain embedder and detector, with the embedder operating on time-domain data, and detector on frequency-domain data. We pair this with an audio activity detection module to further suppress audible artifacts. Evaluations on two datasets of varied fidelity and audio content show substantial gains in watermark robustness after cropping and vocoder attacks, and perceptual transparency was observed in objective scores and subjective listening results. Additionally, ablations show that the cross-domain design is crucial for the success on vocoder attacks. These results highlight the potential to separate signal representations in the embedder and detector while jointly training them with shared information.

## Audio Samples

<div class="sample-list">
	<section class="audio-sample" aria-labelledby="sample-044">
		<h3 id="sample-044">Sample 044 (Music) </h3>
		<div class="audio-grid">
			<div class="audio-option">
				<h4>Reference</h4>
				<audio controls preload="metadata"><source src="{{ '/assets/audio/044-Reference.wav' | relative_url }}" type="audio/wav"></audio>
			</div>
			<div class="audio-option">
				<h4>AudioSeal</h4>
				<audio controls preload="metadata"><source src="{{ '/assets/audio/044-AudioSeal.wav' | relative_url }}" type="audio/wav"></audio>
			</div>
			<div class="audio-option">
				<h4>XAttnMark</h4>
				<audio controls preload="metadata"><source src="{{ '/assets/audio/044-xAttnMark.wav' | relative_url }}" type="audio/wav"></audio>
			</div>
			<div class="audio-option">
				<h4>XDomainMark (Ours)</h4>
				<audio controls preload="metadata"><source src="{{ '/assets/audio/044-XDomainMark.wav' | relative_url }}" type="audio/wav"></audio>
			</div>
		</div>
	</section>

	<section class="audio-sample" aria-labelledby="sample-013">
		<h3 id="sample-013">Sample 013 (Environmental Sounds)</h3>
		<div class="audio-grid">
			<div class="audio-option">
				<h4>Reference</h4>
				<audio controls preload="metadata"><source src="{{ '/assets/audio/013-Reference.wav' | relative_url }}" type="audio/wav"></audio>
			</div>
			<div class="audio-option">
				<h4>AudioSeal</h4>
				<audio controls preload="metadata"><source src="{{ '/assets/audio/013-AudioSeal.wav' | relative_url }}" type="audio/wav"></audio>
			</div>
			<div class="audio-option">
				<h4>XAttnMark</h4>
				<audio controls preload="metadata"><source src="{{ '/assets/audio/013-xAttnMark.wav' | relative_url }}" type="audio/wav"></audio>
			</div>
			<div class="audio-option">
				<h4>XDomainMark (Ours)</h4>
				<audio controls preload="metadata"><source src="{{ '/assets/audio/013-XDomainMark.wav' | relative_url }}" type="audio/wav"></audio>
			</div>
		</div>
	</section>

	<section class="audio-sample" aria-labelledby="sample-003">
		<h3 id="sample-003">Sample 003 (Speech and Noise)</h3>
		<div class="audio-grid">
			<div class="audio-option">
				<h4>Reference</h4>
				<audio controls preload="metadata"><source src="{{ '/assets/audio/003-Reference.wav' | relative_url }}" type="audio/wav"></audio>
			</div>
			<div class="audio-option">
				<h4>AudioSeal</h4>
				<audio controls preload="metadata"><source src="{{ '/assets/audio/003-AudioSeal.wav' | relative_url }}" type="audio/wav"></audio>
			</div>
			<div class="audio-option">
				<h4>XAttnMark</h4>
				<audio controls preload="metadata"><source src="{{ '/assets/audio/003-xAttnMark.wav' | relative_url }}" type="audio/wav"></audio>
			</div>
			<div class="audio-option">
				<h4>XDomainMark (Ours)</h4>
				<audio controls preload="metadata"><source src="{{ '/assets/audio/003-XDomainMark.wav' | relative_url }}" type="audio/wav"></audio>
			</div>
		</div>
	</section>
</div>

## Results against unseen vocoders

We evaluated AudioSeal, XAttnMark, and XDomainMark (ours) after copy-synthesis with two vocoders unseen to any watermarking model during training: BigVGAN v2 at 44.1 kHz and Vocos at 48 kHz. We tested these on the same test datasets as the original paper.

Each vocoder has a **preprocessing control** that follows the same stereo-to-mono downmix and mono-to-stereo replication as the vocoder attack, and resamples to the vocoder's native rate and back only when the input rate differs. The control does not compute mel features or run vocoder synthesis. It therefore shows the effect of channel and sample-rate handling without the vocoder reconstruction itself. For example, the Vocos control on AudioSet needs no sample-rate conversion, while its MUSDB control resamples from 44.1 to 48 kHz and back.

Detection entries report accuracy (standard error), with true-positive and false-positive rates in brackets. Attribution reports message-bit accuracy (standard error). The Average row is the unweighted mean across the five displayed conditions.

### AudioSet holdout (200 clips)

<table class="results-table" id="unseen-vocoder-audioset">
  <thead>
    <tr>
      <th></th>
      <th colspan="2">AudioSeal</th>
      <th colspan="2">XAttnMark</th>
      <th colspan="2">XDomainMark (ours)</th>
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
      <td>98.5 (0.6) <span class="metric-detail">[99.5/2.5]</span></td>
      <td>91.1 (0.5)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td>BigVGAN v2 preprocessing control (44.1 kHz)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.7 (0.2)</td>
      <td>98.5 (0.6) <span class="metric-detail">[99.5/2.5]</span></td>
      <td>91.0 (0.5)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.9 (0.0)</td>
    </tr>
    <tr>
      <td><strong>BigVGAN v2 (44.1 kHz)</strong></td>
      <td><strong>84.8 (1.8) <span class="metric-detail">[83.5/14.0]</span></strong></td>
      <td><strong>63.5 (1.0)</strong></td>
      <td><strong>88.8 (1.6) <span class="metric-detail">[91.5/14.0]</span></strong></td>
      <td><strong>51.3 (1.0)</strong></td>
      <td><strong>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></strong></td>
      <td><strong>89.2 (0.7)</strong></td>
    </tr>
    <tr>
      <td>Vocos preprocessing control (48 kHz)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>99.7 (0.2)</td>
      <td>98.5 (0.6) <span class="metric-detail">[99.5/2.5]</span></td>
      <td>91.0 (0.5)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td><strong>Vocos (48 kHz, third-party checkpoint)</strong></td>
      <td><strong>77.2 (2.1) <span class="metric-detail">[79.0/24.5]</span></strong></td>
      <td><strong>53.7 (1.0)</strong></td>
      <td><strong>93.5 (1.2) <span class="metric-detail">[93.0/6.0]</span></strong></td>
      <td><strong>49.7 (1.3)</strong></td>
      <td><strong>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></strong></td>
      <td><strong>93.2 (0.7)</strong></td>
    </tr>
    <tr>
      <td>Average</td>
      <td>92.4 (4.8) <span class="metric-detail">[92.5/7.7]</span></td>
      <td>83.3 (10.2)</td>
      <td>95.5 (2.0) <span class="metric-detail">[96.6/5.5]</span></td>
      <td>74.8 (9.9)</td>
      <td><strong>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></strong></td>
      <td><strong>96.4 (2.3)</strong></td>
    </tr>
  </tbody>
</table>

### MUSDB18 (20 songs)

<table class="results-table" id="unseen-vocoder-musdb">
  <thead>
    <tr>
      <th></th>
      <th colspan="2">AudioSeal</th>
      <th colspan="2">XAttnMark</th>
      <th colspan="2">XDomainMark (ours)</th>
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
      <td>BigVGAN v2 preprocessing control (44.1 kHz)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>88.1 (2.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td><strong>BigVGAN v2 (44.1 kHz)</strong></td>
      <td><strong>97.5 (2.5) <span class="metric-detail">[95.0/0.0]</span></strong></td>
      <td><strong>64.1 (3.0)</strong></td>
      <td><strong>92.5 (4.2) <span class="metric-detail">[90.0/5.0]</span></strong></td>
      <td><strong>55.6 (2.9)</strong></td>
      <td><strong>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></strong></td>
      <td><strong>86.6 (2.3)</strong></td>
    </tr>
    <tr>
      <td>Vocos preprocessing control (48 kHz)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>88.1 (2.0)</td>
      <td>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></td>
      <td>100.0 (0.0)</td>
    </tr>
    <tr>
      <td><strong>Vocos (48 kHz, third-party checkpoint)</strong></td>
      <td><strong>95.0 (3.5) <span class="metric-detail">[95.0/5.0]</span></strong></td>
      <td><strong>52.5 (2.4)</strong></td>
      <td><strong>97.5 (2.5) <span class="metric-detail">[95.0/0.0]</span></strong></td>
      <td><strong>51.2 (4.0)</strong></td>
      <td><strong>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></strong></td>
      <td><strong>85.0 (2.1)</strong></td>
    </tr>
    <tr>
      <td>Average</td>
      <td>98.5 (1.0) <span class="metric-detail">[98.0/1.0]</span></td>
      <td>83.3 (10.4)</td>
      <td>98.0 (1.5) <span class="metric-detail">[97.0/1.0]</span></td>
      <td>74.2 (8.5)</td>
      <td><strong>100.0 (0.0) <span class="metric-detail">[100.0/0.0]</span></strong></td>
      <td><strong>94.3 (3.5)</strong></td>
    </tr>
  </tbody>
</table>

## Detailed Results

For detailed results, please refer to the [results page]({{ '/results/' | relative_url }}).


<p class="author-footnote">
	* Jianbo Ma contributed to this work while at Dolby Laboratories and is now at Canva Research.
</p>
