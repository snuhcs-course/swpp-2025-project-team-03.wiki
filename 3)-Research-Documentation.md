<details>
<summary><b>Recognizing Uncertainty in Speech</b></summary>  

- published in 2011 (57 citations)

## Topic
The study investigates how **prosody** (intonation, stress, and speech rate) differs when a speaker is **confident** versus **uncertain**, and whether these cues appear **across the whole utterance** or are **localized around critical/target words**.

---

## Method

* **Participants / utterances**

  * 20 speakers: all native English
  * 5 raters
  * 600 utterances total

* **Scripts**

  * Boston public transportation fill-in-the-blank sentences
  * Lexical fill-in-the-blank sentences (with unfamiliar words inserted)

* **Procedure**

  * Speakers recorded their **self-rated confidence** (1–5)
  * Raters judged **perceived confidence** (1–5)

* **Features Used**

  * **Pitch (f0)**

    * minimum, maximum, mean, std, range
    * relative position in utterance of min pitch
    * relative position in utterance of max pitch
    * absolute slope
  * **Intensity (RMS)**

    * minimum, maximum, mean, std
    * relative position in utterance of min intensity
    * relative position in utterance of max intensity
  * **Temporal**

    * total silence, percent silence
    * total duration
    * speaking duration (utterance length − pauses)
    * speaking rate

* **Normalization**

  * z-score normalization **per speaker**

    * For each speaker, all utterances were used to compute ((x - \mu)/\sigma)
    * Each speaker’s mean centered to 0 and std to 1
    * This cancels baseline pitch/loudness/speaking style differences

  ⚠️ **Problem:**
  What happens in a service’s **early stage**, when insufficient per-speaker data is available for reliable normalization?

---

## Results

### Significant features

* ~~**Total duration** (−0.653)~~

  * Sentence length was nearly fixed in this setup; not relevant for our service
* **Total silence** (−0.644)
* ~~**Speaking duration** (−0.515)~~

  * Same issue as above; discarded
* **Percent silence** (−0.459)
* **Absolute slope of f0** (+0.312)

  * Larger values correspond to **final rising intonation** (questions) or **sharp final falls** (statements)
  * Likely: **final falls** (r < 0) = confidence
  * Suggestion: compute **f0 slope specifically at the end of the utterance** as a feature

### Supportive features

* **f0 range**

  * Larger range = more variation in pitch → likely uncertainty
* **min f0, max f0**

  * Very low minima or very high maxima = uncertainty (similar effect as large range)
* **min RMS**

  * Very low intensity suggests uncertainty (quiet speech perceived as low confidence)

---

## Additional findings

* Mismatch: sometimes **speakers reported low confidence**, but **raters perceived them as confident**
* Indicates that **apparent confidence ≠ actual confidence**; speakers may project certainty despite inner doubt

---

## Reflections

* How to adapt **speaker-wise normalization** when user data is sparse remains an open question
* No explicit model/weights were suggested for combining features into an ML predictor of uncertainty
* Study limited to **English speakers**; Korean prosody may differ
* Sentence length was artificially fixed, so features tied to total duration are unsuitable for deployment

---

## Design takeaway for tutoring system

* **Correct + Uncertain:**
  *“You identified the right idea. Let’s review it once more to solidify your reasoning.”*

* **Incorrect + Confident:**
  *“This is a common misconception. Let’s carefully compare the key differences.”*
</details>

<details>
<summary><b>Response latency as a predictor of the accuracy of children's reports</b></summary>  

- published in 2011 (69 citations)

As obvious as it may sound,  
the longer a student takes to select an answer, the more uncertain they are.  

Although the study was conducted in a multiple-choice selection scenario (not directly aligned with our speech-based service),  
the analogy is straightforward:  

Problem presented → student begins recording / begins speaking  

The time lag between these two points can reasonably be considered a meaningful feature for uncertainty. 
</details>