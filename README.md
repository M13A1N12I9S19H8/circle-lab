# **Too Perfect to Be Human? Geometric and Kinematic Features of Freehand Circles for Bot Detection** 

_Preliminary draft: study protocol and pilot implementation (written before data collection)_ 

Manish Raj Subedi · Independent researcher (no institutional affiliation) · December 2026 

**_Status note._** _No dataset has been collected yet. Everything in Sections 4 and 5 is a design and a pre-specified analysis plan. Section 6 reports only a four-stroke pilot made by the author to check that the software pipeline works. It is not evidence for any hypothesis. References were checked against the sources on 4 December 2026; items that could not be fully verified are listed before the reference list._ 

## **Abstract** 

Most CAPTCHAs ask whether a visitor can solve a task that machines find hard. As machine learning has closed that gap, a different idea has gained attention: machines are often too precise, and human imperfection can itself be the signal. We study this idea in its simplest form, a single freehand circle drawn on a small canvas. We describe a pipeline that estimates the best-fit circle for each stroke, expresses deviations in a scale-free polar form, and extracts shape features (roundness error, closure gap, overshoot, radius drift, low-order Fourier harmonics) and timing features (speed variability, duration, start behaviour). We argue that shape accuracy alone is a weak test, because a bot can add synthetic noise to a perfect circle, and that the open question is whether timing and kinematic features separate humans, including careful and skilled ones, from bots that imitate imperfection. We pre-specify five hypotheses, a set of bot families of increasing realism, and an evaluation plan based on leave-oneparticipant-out and leave-one-bot-family-out validation. A working recorder and a demonstration CAPTCHA already exist, and a four-stroke pilot confirms that timestamps and fitted features behave as expected. A full evaluation awaits the dataset. 

**Keywords:** CAPTCHA, behavioural biometrics, bot detection, freehand drawing, circle fitting, motor control 

## **1 Introduction** 

CAPTCHAs have followed an arms race. Distorted text fell to deep learning, and image-selection tasks are increasingly solved by vision models. Behaviour-based systems, which watch how a visitor moves rather than what they answer, were the next step, but synthetic trajectories have been used against them as well (Akrout et al., 2019; Acien et al., 2020; Liu et al., 2024). 

A complementary line of thinking turns the usual assumption around. Machines complete geometric tasks with near-zero error, whereas humans do not. If a task makes human error _visible and measurable_ , then excess precision becomes suspicious. This logic was stated explicitly in a recent master's thesis on ShapeCAP (Öztürk, 2024), which also notes the obvious counter-move: an attacker can deliberately degrade its own performance to look human. 

We look at the most minimal version of this idea. A circle is a task that nearly every person can attempt without reading or language. It has a precise mathematical ideal, so deviation can be defined exactly. It has well-studied properties in the motor-control literature, where roundness and related measures have been used to assess arm function and fine motor control (Rietman et al., 2011; Cohen et al., 2018). We have not located prior work that combines single freehand circles, scale-free geometric features and timing features in a bot-detection setting, but our searches were limited and related work may exist or be under way. We therefore make no claim of priority, and treat the positioning of this study relative to existing work as a question the literature review must settle. 

#### **Planned contributions.** 

1. A reproducible pipeline for fitting and quantifying a freehand circle that is invariant to size and position. 

2. A feature set separating _shape_ from _dynamics_ , with an explicit analysis of which family carries the discriminative signal. 

3. A labelled, device-annotated dataset of timestamped circle strokes, including human, carefulhuman, traced, and several bot families. 

4. An evaluation that tests unseen attack families and skilled users, not only naive bots. 

## **2 Related work** 

**Drawing-based and shape-based CAPTCHAs.** A survey of two decades of CAPTCHA research lists drawing-based schemes as a category. The first, Drawing CAPTCHA (2006), asks users to connect dots with lines, and MotionCAPTCHA asks users to draw a shape resembling a displayed one (Guerar et al., 2021). These schemes test whether a shape is reproduced, not how imperfect the drawing is. CAPTCHaStar uses interactive shape discovery with a moving cursor (Conti et al., 2016). ShapeCAP asks users to follow moving quadrilaterals and classifies humans and bots from tracking data; its stated motivation is to exploit machine precision against attackers, and its own discussion flags that attackers may imitate errors and that its bot data came only from attacks the author built (Öztürk, 2024). A product called Notabot has been announced that asks visitors to draw a server-chosen shape, but we found only its launch page and cannot describe its method. 

**Mouse dynamics for bot detection.** BeCAPTCHA-Mouse builds a neuromotor model of mouse dynamics, trains on human and synthetic bot trajectories, and reports 93% average accuracy on highly realistic bots from a single trajectory (Acien et al., 2020). Industry write-ups describe common naive bot signatures, such as very few movement events or near-zero acceleration (Brissmyr, n.d.). On the attack side, reinforcement learning has been used against reCAPTCHA v3 (Akrout et al., 2019), and a diffusionbased generator reproduces features such as slow initiation and directional force differences while reducing detector accuracy relative to other generators (Liu et al., 2024). 

**Circle drawing in motor research.** Circle area and roundness differ significantly between stroke survivors and healthy participants and correlate with a clinical motor scale (Rietman et al., 2011). Circle drawing and circle tracing are argued to probe different aspects of fine motor control (Cohen et al., 2018), and continuous circle tracing has been used to study motor adaptation (Cohen et al., 2019). A public dataset of circle drawing and circle tracing by 125 healthy participants on a graphic pen tablet also exists (Quarta et al., 2021). It uses pen-tablet input rather than web input devices, so it complements rather than 

replaces data collection here, and its reuse terms must be checked. Clinical clock-drawing analysis grades roundness from radius measured at equal angular intervals with a least-squares fit, which is close to our polar-deviation representation. Informal work on judging freehand circle competitions fits an ideal circle and measures area ratio and path distance (Höhle, 2018). These sources establish that roundness measures are standard; they are not CAPTCHA studies. 

**Circle fitting.** The algebraic fit of Kåsa (1976) is fast, but it is known to be heavily biased toward small circles when only an incomplete arc is observed, and higher-order error analysis shows that the geometric (orthogonal-distance) fit is more accurate than the common algebraic fits (Al-Sharadqah and Chernov, 2009). We use the algebraic fit to initialise the geometric one. 

## **3 Threat model and design goals** 

**Attacker.** A script that submits strokes through the page’s normal input events or, in the worst case, directly to the verification endpoint. We distinguish five attacker capabilities of increasing strength: 

- **A0, geometric:** emits an exact circle at constant speed. 

- **A1, noisy geometry:** adds random or low-frequency shape noise, but timing remains mechanical. 

- **A2, noisy geometry with human-like timing:** adds a plausible speed profile. 

- **A3, replay:** replays recorded human strokes, possibly with small perturbations. 

- **A4, generative:** a model trained on human strokes produces new strokes. 

Human-relay attacks (paying a person to solve the challenge) are out of scope, as they are for every behavioural CAPTCHA. 

**Design goals.** (G1) Low friction: one stroke, a few seconds. (G2) Scale invariance: the verdict must not depend on circle size. (G3) Graceful treatment of skilled humans: a very accurate person must not be rejected on accuracy alone. (G4) Accessibility: users with tremor or atypical motor control need an alternative path. (G5) Server-side decision: raw points are verified on the server, never trusted from the client. 

## **4 Method** 

### **4.1 Capture** 

Strokes are captured on an HTML canvas through Pointer Events. We read coalesced events to recover the full input rate and store each point as (x, y, t), with t in milliseconds relative to stroke start. Device metadata is stored with each stroke: pointer type, canvas size, device pixel ratio, screen size, and a truncated user-agent string. 

### **4.2 Resampling and fitting** 

Pointer devices sample at uneven spatial density, so slow segments would dominate a naive fit. We resample every stroke to N = 360 points of equal arc-length spacing, interpolating timestamps linearly. We then estimate centre (a, b) and radius R as follows: 

1. **Algebraic initialisation (Kåsa).** Solve x² + y² = 2ax + 2by + c by linear least squares, with R = √(c + a² + b²). 

2. **Geometric refinement.** Minimise Σ(√((xᵢ − a)² + (yᵢ − b)²) − R)² by Gauss–Newton iteration until the step norm falls below 1e-10 or 100 iterations are reached. 

### **4.3 Polar deviation representation** 

For each resampled point we compute rᵢ, the distance to the fitted centre, and an unwrapped angle θᵢ. An ideal circle is r(θ) = R. We define the scale-free deviation 

_d(θ) = (r(θ) − R) / R,_ 

so strokes of different sizes are directly comparable. 

### **4.4 Features** 

|Family|Feature|Definition|
|---|---|---|
|Shape|RMS error|√mean(d²), as % of R|
|Shape|Max deviation|max |d|, as % of R|
|Shape|Closure gap|distance between first and last point, as % of R|
|Shape|Coverage / overshoot|total swept angle; swept angle beyond 360°|
|Shape|Radius drift|slope of d against swept angle, per turn|
|Shape|Harmonics k = 2, 3, 4|amplitudes of d(θ) resampled over one turn; k = 2 is<br>ellipse-like distortion|
|Shape|Direction, start angle|clockwise or counter-clockwise; start position<br>relative to the top|
|Dynamics|Duration, mean<br>speed|total time; path length divided by time (also<br>normalised by R)|
|Dynamics|Speed variability|coefficient of variation of arc-length speed|
|Dynamics (planned)|Acceleration profile,<br>pauses, start and end<br>kinematics|to be defined from the data|
|Dynamics (planned)|Speed–curvature<br>coupling|relation between speed and local curvature, a<br>classical regularity in drawing movements<br>(Lacquaniti et al., 1983)|



Shape features are scale-free by construction. Speed features are reported both in pixels per second and relative to R, because the absolute canvas size in the final CAPTCHA will be small and device-dependent. 

### **4.5 Decision rules** 

The current demonstration uses a deliberately simple rule: reject as “too perfect” when RMS error is below 0.1% of R, and accept any complete, closed circle with larger deviation. This rule exists to demonstrate the interaction. It is _expected to fail_ against A1 and above, and it may wrongly reject very skilled humans. The research question is what replaces it. We will compare (i) a threshold on shape error alone, (ii) a threshold on a combined shape-and-dynamics score, (iii) supervised classifiers (regularised logistic regression, gradient-boosted trees), and (iv) a one-class model trained on human strokes only, which can flag attack families never seen in training, at the cost of more false rejections. 

## **5 Study protocol** 

### **5.1 Pre-specified hypotheses** 

- **H1.** Shape error alone separates A0 bots from humans but not A1–A4 bots. 

- **H2.** Adding timing and kinematic features raises discrimination of A1 and A2 bots from humans relative to shape features alone. 

- **H3.** Human participants asked to draw as accurately as possible overlap with A1 bots in shapefeature space, but remain separable in the joint shape-and-dynamics space. 

- **H4.** Traced or aided circles show lower shape error than freehand circles and different kinematics from both freehand circles and bots. 

- **H5.** Scale-free shape features transfer across input devices with at most modest loss, whereas speed features require device-specific treatment. 

If H2 and H3 are not supported, the main conclusion of the paper will be negative: shape-based circle challenges are not a sufficient bot barrier. We regard that as a publishable result. 

### **5.2 Participants and devices** 

Target: at least 30 participants, each contributing about 13 strokes, giving roughly 400 human strokes. Participants will be adults (18 or older) of Nepali origin, recruited by the author through personal and professional networks and online communities; participation is voluntary and unpaid. Input devices will include mouse, trackpad, touchscreen and, where available, stylus, with pointer type recorded and analysed separately. A power analysis based on pilot variance will refine these numbers. 

### **5.3 Human conditions** 

Each participant completes: 5 circles at natural speed; 5 circles asking for maximum accuracy; 3 fast circles; and, if willing, 3 circles with the non-dominant hand. A separate small group draws circles using a printed template or physical guide, labelled _traced_ . Instructions are standardised: one stroke, close the circle near the start. 

### **5.4 Bot corpora** 

We generate at least 100 strokes per family, with parameters randomised to cover plausible attacker settings. A0 and A1 are parametric. A2 combines A1 shape noise with speed profiles sampled from the 

training participants. A3 replays held-out participants’ strokes with small spatial and temporal jitter. A4 is deferred to a second phase and will use a generator trained only on the training participants. Real programmatic input through the page’s event handlers, such as browser-automation tools, will be recorded separately and labelled _scripted_ , because injected events may differ from synthetic points at the timing level. 

### **5.5 Evaluation** 

We report area under the ROC curve, equal error rate, and false rejection rate of humans at fixed false acceptance of bots (for example 1% and 5%). We use **leave-one-participant-out** cross-validation to estimate performance on unseen people and **leave-one-bot-family-out** validation to estimate performance on unseen attacks. We report results by input device and by human condition, with special attention to the maximum-accuracy group. Feature importance will be examined to determine whether the signal comes from shape or dynamics. 

### **5.6 Ethics and data handling** 

The author is an independent researcher with no institutional ethics committee, and this study has not undergone formal ethics review. The author judged it to be low risk: participants are consenting adults, the task is a few minutes of drawing on a screen, the study software collects no names, contact details, health information or IP addresses, and participation is voluntary and unpaid. This is a self-assessment, not an approval, and the consent form says so explicitly. Every participant reads and agrees to a bilingual (English and Nepali) consent form before taking part (Appendix B). Journals or conferences that require formal approval or an exemption determination may not accept the human-participant data, so the author will check each venue’s policy before submission. Participants give informed consent and are told what is stored. Identifiers are anonymous random tags. We do not collect names or contact information, we truncate the user-agent string, and participants may withdraw their data. Because a labelled humanand-bot dataset with detection thresholds could help attackers tune imitation, we will consider releasing human data and features while staging the release of attack code and exact thresholds. 

## **6 Pilot implementation and observations** 

We implemented (i) a recorder that stores raw strokes and features and exports JSON and CSV, and (ii) a demonstration CAPTCHA in which a human-like stroke is accepted and a near-perfect circle is rejected. To check the pipeline, the author recorded three freehand mouse strokes and one synthetic perfect circle on a 534 px canvas. **This is a single-participant functional test with n = 4.** 

|Stroke|Fitted R<br>(px)|RMS error (% of<br>R)|Closure gap (%<br>of R)|Speed CV|Duration (s)|
|---|---|---|---|---|---|
|Human 1|119|4.25|19.2|0.57|2.8|
|Human 2|128|9.29|12.9|0.77|4.2|
|Human 3|103|6.28|5.7|0.63|3.9|
|Syntheticperfect|171|0.00|0.0|0.00|1.5|



|Stroke|Fitted R<br>(px)|RMS error (% of<br>R)|Closure gap (%<br>of R)|Speed CV|Duration (s)|
|---|---|---|---|---|---|



What the pilot does show is limited to engineering checks. Timestamps were monotonic with no duplicates, and the median interval between points for human strokes was about 7 ms. The synthetic circle, as designed, has zero shape error and constant speed, so it is trivially separated. The human strokes are fairly rough (closure gaps of up to 19% of R, one stroke with a radius drift of about −10% per turn, ellipse-like k = 2 amplitudes of about 4–8%). These numbers suggest that a casual mouse user is easy to distinguish from an A0 bot. They say nothing about careful users or about A1–A4 attackers, which is where the scientific question lies. 

## **7 Limitations and threats to validity** 

- **Training-data bias.** Bot data produced by the researchers reflects the researchers’ imagination, a limitation also acknowledged in ShapeCAP. Leave-one-family-out validation reduces but does not remove this problem. 

- **Small canvas and device variation.** The final CAPTCHA canvas will be small, so quantisation and input noise will weigh more heavily in relative error. Shape features computed from small circles need re-validation. 

- **Skilled and assisted users.** Very accurate humans, and people using assistive devices or with motor conditions, may be falsely rejected. We treat this as a primary outcome, not a footnote. 

- • **Imitation.** Any published decision rule can be targeted by a generator. Reported accuracy against our own bots is an upper bound on real-world robustness. 

- **Client-side trust.** Strokes reaching the server may be fabricated outright. Features based on raw coordinates cannot substitute for server-side checks, rate limiting, and complementary signals. 

- **Participant sample.** Convenience samples under-represent age groups, disabilities and input habits. Restricting participants to adults of Nepali origin further limits generalisation to other populations, languages and device habits. No formal ethics review was obtained (Section 5.6). 

## **8 Plan and expected outcomes** 

1. Finalise the consent form (Appendix B), pilot it with a few participants, and check the target venue’s ethics policy. 

2. Collect the human dataset (all conditions) and the parametric bot families A0–A3, with scriptedinput recordings. 

3. Run the pre-specified analyses for H1–H5 and report all results, including null results. 

4. In a second phase, build the A4 generative attacker and test the strongest detector against it. 

5. Release the pipeline, anonymised human data and feature tables, and a staged release of attack tooling. 

The most useful outcome is not a high accuracy number but a map of which feature families survive which attacker, and where skilled humans sit in that map. 

## **References** 

_Checked against publisher, preprint-server or institutional pages on 4 December 2026. Still to confirm: the publication date of Brissmyr; the full author lists of Rietman et al. (2011) and Guerar et al. (2021); and the reuse terms of the Quarta et al. dataset. Akrout et al. (2019) is cited as listed in Öztürk (2024) and was not opened directly._ 

- Acien, A., Morales, A., Fierrez, J., Vera-Rodriguez, R. (2020). BeCAPTCHA-Mouse: Synthetic mouse trajectories and improved bot detection. arXiv:2005.00890. 

- Akrout, I., Feriani, A., Akrout, M. (2019). Hacking Google reCAPTCHA v3 using reinforcement learning. arXiv:1903.01003. 

- Al-Sharadqah, A., Chernov, N. (2009). Error analysis for circle fitting algorithms. Electronic Journal of Statistics, 3, 886–911. https://doi.org/10.1214/09-EJS419 

- Brissmyr, J. (n.d.). Bot or not: Can you spot the automated mouse movements? Castle blog. https://castle.io/blog/bot-or-not-can-you-spot-the-automated-mouse-movements (accessed 4 December 2026; publication date not verified). 

- Cohen, E. J., Bravi, R., Bagni, M. A., Minciacchi, D. (2018). Precision in drawing and tracing tasks: Different measures for different aspects of fine motor control. Human Movement Science, 61, 177–188. https://doi.org/10.1016/j.humov.2018.08.004 

- Cohen, E. J., Wei, K., Minciacchi, D. (2019). Visuomotor perturbation in a continuous circle tracing task: novel approach for quantifying motor adaptation. Scientific Reports, 9, 18679. https://doi.org/10.1038/s41598-019-55241-4 

- Conti, M., Guarisco, C., Spolaor, R. (2016). CAPTCHaStar! A novel CAPTCHA based on interactive shape discovery. Applied Cryptography and Network Security (ACNS). arXiv:1503.00561. 

- Guerar, M., et al. (2021). Gotta CAPTCHA ’Em All: A survey of twenty years of the human-orcomputer dilemma. ACM Computing Surveys, 54(9). arXiv:2103.01748. 

- Höhle, M. (2018). Judging freehand circle drawing competitions. Theory meets practice (blog). https://staff.math.su.se/hoehle/blog/2018/07/31/circle.html 

- Kåsa, I. (1976). A curve fitting procedure and its error analysis. IEEE Transactions on Instrumentation and Measurement, 25(1), 8–14. https://doi.org/10.1109/TIM.1976.6312298 

- Lacquaniti, F., Terzuolo, C., Viviani, P. (1983). The law relating the kinematic and figural aspects of drawing movements. Acta Psychologica, 54, 115–130. https://doi.org/10.1016/00016918(83)90027-6 

- Liu, J., Cui, Z., Ge, W., Zhan, P. (2024). DMTG: A human-like mouse trajectory generation bot based on entropy-controlled diffusion networks. arXiv:2410.18233. 

- Öztürk, M. A. (2024). ShapeCAP: A secure and user friendly CAPTCHA method. MSc thesis, TU Delft. https://repository.tudelft.nl/record/uuid:cd3f8e74-a035-4f40-b46d-307b4a8eadfc 

- Quarta, E., Bravi, R., Minciacchi, D., Cohen, E. J. (2021). Circle drawing and tracing dataset for evaluation of fine motor control. Data in Brief, 35, 106763. https://doi.org/10.1016/j.dib.2021.106763 

- Rietman, J. S., Houwink, A., Molier, B. I., Krabben, T., et al. (2011). Circle drawing as evaluative movement task in stroke rehabilitation: an explorative study. Journal of NeuroEngineering and Rehabilitation, 8, 15. https://doi.org/10.1186/1743-0003-8-15 

## **Appendix A: Feature computation details** 

**Swept angle.** After computing θᵢ = atan2(yᵢ − b, xᵢ − a), we unwrap the sequence so that consecutive differences lie in (−π, π]. Coverage is |θ_N − θ_1|, converted to degrees. Direction is the sign of θ_N − θ_1 (positive is clockwise on a screen whose y-axis points down). 

**Harmonic amplitudes.** We resample d over one full turn at 128 uniform angles φ = 2πj/128. Forⱼ harmonic k, the amplitude is (2/128)·|Σ d(φ )·e^(−ikφ )|. Where a stroke covers less than 360°, the finalⱼ ⱼ ⱼ value is held, and the stroke is flagged as incomplete. 

**Speed variability.** Between consecutive resampled points the arc-length step is constant, so speed is that step divided by the interpolated time difference. Intervals with zero time difference are skipped. The coefficient of variation is the standard deviation divided by the mean of these speeds. 

**Reproducibility.** The recorder exports each stroke as an array of [x, y, t] triples plus metadata, so every feature in this paper can be recomputed from the raw data with improved methods. 

## **Appendix B: Participant consent** 

Participants read and agree to a bilingual (English and Nepali) consent form before taking part. It states the purpose, the data collected and not collected, risks, voluntary participation and withdrawal, storage and sharing, and that the study has not had a formal ethics review. The form is provided as a separate document: <u>Participant Information and Consent Form.</u> 

