# Subtle Misogyny Dataset Collection

This document catalogs datasets relevant to subtle misogyny detection, organized by their alignment with the taxonomy categories.

---

## 1. AMBIVALENT SEXISM DATASETS

### Ambivalent Sexism Inventory (ASI) Related

| Dataset | Description | Categories Covered | Source |
|---------|-------------|-------------------|--------|
| **Sexism_ASI** | Survey responses based on Glick & Fiske's Ambivalent Sexism Inventory | Hostile Sexism, Benevolent Sexism, Protective Paternalism | [Original Paper](https://doi.org/10.1037/0022-3514.70.3.491) |
| **Benevolent Sexism Corpus** | Annotated social media posts for benevolent sexism | Protective Paternalism, Complementary Gender Differentiation | Academic research |

---

## 2. EDOS (Explainable Detection of Online Sexism)

### SemEval-2023 Task 10

| Dataset | Description | Categories Covered | Source |
|---------|-------------|-------------------|--------|
| **EDOS Dataset** | 20,000 Reddit/Gab posts with hierarchical labels | Threats, Derogation, Animosity, Prejudiced Discussion | [SemEval-2023](https://github.com/rewire-online/edos) |
| **EDOS Training Set** | Labeled examples for sexism detection | All EDOS subcategories | [CodaLab](https://codalab.lisn.upsaclay.fr/competitions/7124) |

**Label Hierarchy:**
- Task A: Binary (sexist/not sexist)
- Task B: 4 categories (threats, derogation, animosity, prejudiced discussion)
- Task C: 11 fine-grained vectors

---

## 3. MICROAGGRESSIONS DATASETS

| Dataset | Description | Categories Covered | Source |
|---------|-------------|-------------------|--------|
| **MicroAggressions Twitter** | Twitter posts annotated for microaggressions | Sexual Objectification, Assumption of Inferiority | [Breitfeller et al., 2019](https://aclanthology.org/D19-1176/) |
| **Implicit Hate Corpus** | Implicit stereotypes and microaggressions | Micro-insults, Micro-assaults | [ElSherief et al., 2021](https://aclanthology.org/2021.naacl-main.298/) |
| **Social Bias Inference Corpus (SBIC)** | 150K posts with implied bias annotations | All microaggression types | [Sap et al., 2020](https://maartensap.github.io/social-bias-frames/) |

---

## 4. EVERYDAY SEXISM DATASETS

| Dataset | Description | Categories Covered | Source |
|---------|-------------|-------------------|--------|
| **Everyday Sexism Project** | 100,000+ first-person accounts of sexism | Public Space, Institutional, Domestic, Media/Digital | [everydaysexism.com](https://everydaysexism.com/) |
| **Street Harassment Dataset** | Reports of public harassment | Street Harassment, Transport | Hollaback! / academic studies |
| **Workplace Sexism Corpus** | Workplace discrimination reports | Work/Office, Management | Various HR research |
| **Gaming Toxicity Dataset** | Harassment in online games | Games, Online Comments | [Fair Play Alliance](https://fairplayalliance.org/) |
| **Reddit Harassment Dataset** | Harassment on Reddit platform | Online Comments | [Chandrasekharan et al., 2017](https://dl.acm.org/doi/10.1145/3134666) |

---

## 5. CALL ME SEXIST DATASET

| Dataset | Description | Categories Covered | Source |
|---------|-------------|-------------------|--------|
| **Call Me Sexist, But...** | 6,325 statements with sexism annotations | Stereotypes, Endorsement of Inequality, Benevolent/Hostile Attitudes | [Samory et al., 2021](https://github.com/gesiscss/theory-driven-sexism-detection) |

**Subcategories in dataset:**
- Behavioral expectations
- Physical expectations  
- Role stereotypes
- Inequality endorsement

---

## 6. MD GENDER DATASET

| Dataset | Description | Categories Covered | Source |
|---------|-------------|-------------------|--------|
| **MD Gender** | Multi-dimensional gender bias annotations | ABOUT, TO/PARTNER, AS/SELF dimensions | [Dinan et al., 2020](https://github.com/facebookresearch/md_gender) |
| **WinoBias** | Coreference resolution with gender bias | Gender of subject/object | [Zhao et al., 2018](https://github.com/uclanlp/corefBias) |
| **WinoGender** | Gender bias in NLP systems | Speaker/Subject gender | [Rudinger et al., 2018](https://github.com/rudinger/winogender-schemas) |

---

## 7. BIASLY-ALIGNED DATASETS

| Dataset | Description | Categories Covered | Source |
|---------|-------------|-------------------|--------|
| **HatEval (SemEval-2019 Task 5)** | Hate speech against women/immigrants | Dehumanization, Gendered Slurs | [SemEval-2019](https://competitions.codalab.org/competitions/19935) |
| **AMI (Automatic Misogyny Identification)** | Misogyny in Twitter data | Dehumanization, Sexualization | [Evalita 2018](https://amievalita2018.wordpress.com/) |
| **AMI IberEval 2018** | Spanish/English misogyny detection | All Biasly categories | [IberEval](https://amiibereval2018.wordpress.com/) |
| **Misogyny Dataset (Waseem)** | Annotated tweets for misogyny | Anti-feminism, Gender Essentialism | [Waseem & Hovy, 2016](https://aclanthology.org/N16-2013/) |
| **Reddit Misogyny Dataset** | Posts from misogynistic subreddits | Intersectional misogyny, AWALT | [Guest et al., 2021](https://aclanthology.org/2021.eacl-main.114/) |
| **GenderBias-WWW** | Gender bias on the web | Sexualization, Trivialization | Various academic sources |
| **Online Misogyny Dataset** | Multi-platform misogyny corpus | Rape threats, Sexual violence | [Anzovino et al., 2018](https://aclanthology.org/L18-1443/) |
| **Slur Usage Dataset** | Gendered and racial slurs | Gendered Slurs | [Kurrek et al., 2020](https://aclanthology.org/2020.alw-1.7/) |

---

## 8. EXIST 2023 DATASET

| Dataset | Description | Categories Covered | Source |
|---------|-------------|-------------------|--------|
| **EXIST 2021** | Sexism identification in English/Spanish | Binary sexism detection | [IberLEF 2021](http://nlp.uned.es/exist2021/) |
| **EXIST 2022** | Extended with sexism categorization | Stereotypes, objectification, violence | [IberLEF 2022](http://nlp.uned.es/exist2022/) |
| **EXIST 2023** | Source intention annotation | Direct Sexist, Reported, Judgmental | [IberLEF 2023](http://nlp.uned.es/exist2023/) |

**EXIST 2023 Tasks:**
- Task 1: Sexism Identification (binary)
- Task 2: Source Intention (direct/reported/judgmental)
- Task 3: Sexism Categorization (ideological, stereotyping, objectification, etc.)

---

## 9. MANOSPHERE DATASETS

| Dataset | Description | Categories Covered | Source |
|---------|-------------|-------------------|--------|
| **Manosphere Dataset** | 1.5M posts from Reddit manosphere | AWALT, Alpha/Beta, Hypergamy | [Ribeiro et al., 2021](https://github.com/anonymous-sp/manosphere-corpus) |
| **Incels.me Forum Dataset** | Incel community posts | All manosphere categories | [Jaki et al., 2019](https://www.frontiersin.org/articles/10.3389/fpsyg.2019.01351/full) |
| **Red Pill Subreddit Corpus** | r/TheRedPill archived content | Holding Frame, Dread Game, Push-Pull | Academic research |
| **PUA Forums Dataset** | Pick-up artist community data | Love Bombing, Reframing, Pressure Flip | Various research |
| **MGTOW Dataset** | Men Going Their Own Way content | Hypergamy, AWALT generalizations | Reddit archives |
| **Manipulation Detection Corpus** | Annotated manipulation tactics | Gaslighting, Consent Erosion | [Magu & Luo, 2018](https://aclanthology.org/W18-5120/) |

---

## 10. ADDITIONAL RELEVANT DATASETS

### Implicit Bias & Subtle Discrimination

| Dataset | Description | Categories Covered | Source |
|---------|-------------|-------------------|--------|
| **Implicit Hate Speech Dataset** | Coded/implicit hate speech | Subtle microaggressions | [ElSherief et al., 2021](https://aclanthology.org/2021.naacl-main.298/) |
| **Latent Hatred Dataset** | Implicit stereotypes in text | Stereotype reinforcement | [Breitfeller et al., 2019](https://aclanthology.org/D19-1176/) |
| **Toxicity in Text** | Jigsaw/Google toxicity annotations | Multiple harm types | [Jigsaw](https://www.kaggle.com/c/jigsaw-unintended-bias-in-toxicity-classification) |
| **Civil Comments Dataset** | 2M comments with toxicity labels | Gender-based toxicity | [Borkan et al., 2019](https://www.kaggle.com/c/jigsaw-unintended-bias-in-toxicity-classification) |

### Stereotype Datasets

| Dataset | Description | Categories Covered | Source |
|---------|-------------|-------------------|--------|
| **StereoSet** | Stereotypes in language models | Gender stereotypes | [Nadeem et al., 2020](https://github.com/moinnadeem/StereoSet) |
| **CrowS-Pairs** | Crowdsourced stereotype pairs | Gender bias pairs | [Nangia et al., 2020](https://github.com/nyu-mll/crows-pairs) |
| **UnQover** | Stereotype quantification | Occupational gender bias | [Li et al., 2020](https://aclanthology.org/2020.emnlp-main.447/) |
| **RealToxicityPrompts** | Toxicity generation analysis | Gendered toxicity | [Gehman et al., 2020](https://allenai.org/data/real-toxicity-prompts) |

### Conversational & Dialogue Datasets

| Dataset | Description | Categories Covered | Source |
|---------|-------------|-------------------|--------|
| **ConvAbuse** | Abuse in conversations | Domestic abuse patterns | [Cercas Curry et al., 2021](https://aclanthology.org/2021.emnlp-main.587/) |
| **DECO (Domestic Abuse Corpus)** | Dialogue patterns of abuse | Coercive control tactics | Academic research |
| **Bot-Adversarial Dialogue** | Harmful dialogue detection | Manipulation patterns | [Xu et al., 2020](https://aclanthology.org/2021.naacl-main.235/) |

---

## 11. CROSS-CUTTING DATASETS

These datasets span multiple taxonomy categories:

| Dataset | Description | Coverage | Source |
|---------|-------------|----------|--------|
| **Social Bias Frames (SBIC)** | 150K posts with structured bias annotations | Microaggressions, Stereotypes, All bias types | [Sap et al., 2020](https://maartensap.github.io/social-bias-frames/) |
| **Multilingual Hate Speech** | Multi-language hate speech corpus | All hate categories | [Ousidhoum et al., 2019](https://aclanthology.org/D19-1474/) |
| **Gab Hate Corpus** | Hate on Gab platform | Misogyny, sexism | [Kennedy et al., 2020](https://osf.io/edua3/) |
| **Hatebase** | Multilingual hate term database | Slurs, derogation | [hatebase.org](https://hatebase.org/) |
| **TweetEval - Hate** | Twitter hate speech benchmark | Gender-based hate | [Barbieri et al., 2020](https://github.com/cardiffnlp/tweeteval) |

---

## TAXONOMY MAPPING SUMMARY

| Taxonomy Category | Primary Datasets | Secondary Datasets |
|-------------------|------------------|-------------------|
| **Ambivalent Sexism** | ASI Corpus, Call Me Sexist | SBIC, EDOS |
| **EDOS** | EDOS SemEval-2023 | HatEval, AMI |
| **Microaggressions** | MicroAggressions Twitter, SBIC | Implicit Hate Corpus |
| **Everyday Sexism** | Everyday Sexism Project | Reddit datasets, Gaming Toxicity |
| **Call Me Sexist** | Call Me Sexist But... | EXIST datasets |
| **MD Gender** | MD Gender, WinoBias | WinoGender |
| **Biasly** | AMI, HatEval, Reddit Misogyny | SBIC, Online Misogyny |
| **EXIST 2023** | EXIST 2021/2022/2023 | Call Me Sexist |
| **Manosphere** | Manosphere Corpus, Incels Dataset | Red Pill Corpus, PUA Forums |

---

## DATASET ACCESS NOTES

### Freely Available
- EDOS (GitHub/CodaLab)
- SBIC (Hugging Face)
- Call Me Sexist (GitHub)
- EXIST series (IberLEF)
- WinoBias/WinoGender (GitHub)
- StereoSet/CrowS-Pairs (GitHub)

### Requires Registration/Agreement
- Everyday Sexism Project (research agreement)
- AMI datasets (shared task registration)
- HatEval (SemEval agreement)
- Jigsaw datasets (Kaggle)

### Academic Request Required
- Manosphere Corpus (author contact)
- Incels datasets (ethics approval often needed)
- Some Reddit archives (research request)

---

## RECOMMENDED PRIORITY DATASETS

For comprehensive coverage of your taxonomy, prioritize these datasets:

1. **EDOS (SemEval-2023)** - Covers threats, derogation, animosity, prejudiced discussion
2. **SBIC (Social Bias Frames)** - Broad coverage of implicit bias and microaggressions
3. **Call Me Sexist, But...** - Theory-driven sexism with fine-grained categories
4. **EXIST 2023** - Source intention (direct/reported/judgmental)
5. **Manosphere Corpus** - Covers red pill/incel/PUA manipulation tactics
6. **AMI (Evalita/IberEval)** - Misogyny identification
7. **MD Gender** - Multi-dimensional gender perspective
8. **Implicit Hate Corpus** - Subtle, coded discrimination

---

## ADDITIONAL RESOURCES TO EXPLORE

### Shared Tasks & Competitions
- SemEval hate speech tasks (annual)
- IberLEF/IberEval (Spanish NLP focus)
- Evalita (Italian NLP)
- FIRE (Indian languages)
- GermEval (German)

### Data Repositories
- Hugging Face Datasets Hub
- Papers With Code (Hate Speech Detection)
- ACL Anthology (search: misogyny, sexism, gender bias)

### Research Groups
- The Language and Social Computing Lab (NYU)
- UNED NLP Group (EXIST organizers)
- Facebook AI Research (MD Gender)
- Allen Institute for AI (toxicity)

---

*Last updated: January 2026*
*Aligned with taxonomy.md categories*
