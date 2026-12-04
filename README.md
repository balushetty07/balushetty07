<a id="top"></a>

<div align="center">

  <!-- Animated hero: retain the dark-to-green identity -->
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,55:14532D,100:22C55E&height=220&section=header&text=BALU%20S&fontSize=48&fontColor=F8FAFC&fontAlignY=35&desc=ELECTRONICS%20%E2%80%A2%20SOFTWARE%20%E2%80%A2%20APPLIED%20MACHINE%20LEARNING&descAlignY=57&descSize=15&animation=fadeIn" alt="Balu S — Electronics, software and applied machine learning" width="100%" />

  <br />

  <!-- Animated role / focus line -->
  <img src="https://readme-typing-svg.demolab.com?font=Manrope&weight=600&size=19&pause=1200&color=16A34A&center=true&vCenter=true&width=820&height=45&lines=ECE+undergraduate+at+JSS+STU%2C+Mysuru;Building+practical+software+and+ML+projects;Exploring+NLP%2C+RAG+and+AI-powered+applications;Learning+signal+processing+with+MATLAB;Understand+%E2%86%92+Build+%E2%86%92+Evaluate+%E2%86%92+Improve" alt="Animated introduction" />

  <p>
    <a href="https://github.com/balushetty07"><img src="https://img.shields.io/badge/GitHub-Projects%20%26%20Code-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
    <a href="https://www.linkedin.com/in/balushetty07"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="https://spam-guard-protection.vercel.app/"><img src="https://img.shields.io/badge/Spam%20Guard-Live%20Demo-15803D?style=flat-square&logo=vercel&logoColor=white" alt="Spam Guard live demo" /></a>
    <a href="https://note-mind-web.vercel.app/"><img src="https://img.shields.io/badge/NoteMind-Live%20Demo-2563EB?style=flat-square&logo=vercel&logoColor=white" alt="NoteMind live demo" /></a>
  </p>

  <p>
    <img src="https://komarev.com/ghpvc/?username=balushetty07&style=flat-square&color=16A34A&label=PROFILE%20VIEWS" alt="Profile views" />
    <img src="https://img.shields.io/github/followers/balushetty07?style=flat-square&label=FOLLOWERS&color=0F766E" alt="GitHub followers" />
  </p>

</div>

<p align="center">
  <a href="#about">About</a> &nbsp; · &nbsp;
  <a href="#selected-work">Selected work</a> &nbsp; · &nbsp;
  <a href="#toolkit">Toolkit</a> &nbsp; · &nbsp;
  <a href="#coursework">Coursework</a> &nbsp; · &nbsp;
  <a href="#activity">GitHub activity</a> &nbsp; · &nbsp;
  <a href="#connect">Connect</a>
</p>

---

## About

I'm an **Electronics and Communication Engineering undergraduate at JSS Science and Technology University (formerly SJCE), Mysuru, India**. I'm interested in the space where **software, applied machine learning and electronics engineering** meet.

I learn by building: turning a concept into a working implementation, testing how it behaves, studying the results and documenting what still needs improvement. My projects range from NLP-based message classification and retrieval-augmented study tools to MATLAB experiments in digital signal processing and video analysis.

<table>
  <tr>
    <td width="33%" valign="top">
      <p><strong>EDUCATION</strong></p>
      <p>Electronics & Communication Engineering<br />JSS Science and Technology University<br />Mysuru, India</p>
    </td>
    <td width="33%" valign="top">
      <p><strong>AREAS I EXPLORE</strong></p>
      <p>Applied ML · NLP · RAG<br />Python applications<br />DSP · Image & video processing</p>
    </td>
    <td width="33%" valign="top">
      <p><strong>HOW I WORK</strong></p>
      <p>Understand the problem<br />Build and test<br />Evaluate and document</p>
    </td>
  </tr>
</table>

I value projects that I can explain clearly: the problem, the design choices, the implementation, the evaluation and the limitations. I'm continuing to strengthen my programming and engineering fundamentals through coursework and hands-on practice.

---

## Selected work

A selection of projects that show how I apply software and engineering concepts. Each repository contains the implementation details, setup instructions and current scope.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 · Spam Guard</h3>
      <p><strong>Three-model SMS spam classification</strong></p>
      <p>
        A deployed web application that classifies a text message as <code>SPAM</code> or
        <code>HAM</code>. It combines shared text preprocessing and TF-IDF features with
        three selectable supervised-learning models.
      </p>
      <p><strong>Implemented</strong></p>
      <ul>
        <li>Multinomial Naive Bayes, Logistic Regression and an MLP neural network.</li>
        <li>FastAPI endpoint for predictions and model information.</li>
        <li>Model comparison using accuracy, precision, recall, F1-score and confusion matrices.</li>
        <li>Responsive HTML, CSS and JavaScript interface with model insights.</li>
      </ul>
      <p><strong>Held-out test snapshot</strong></p>
      <p>
        <strong>97.31% accuracy</strong> — Naive Bayes<br />
        <strong>94.63% spam recall</strong> — Logistic Regression and MLP
      </p>
      <p><sub>Measured on 1,115 held-out messages in the evaluation report dated 2 December 2026. These results describe one test split, not guaranteed performance on future messages.</sub></p>
      <p>
        <a href="https://spam-guard-protection.vercel.app/"><strong>Live demo ↗</strong></a>
        &nbsp;·&nbsp;
        <a href="https://github.com/balushetty07/spam-guard"><strong>Source code ↗</strong></a>
      </p>
      <p>
        <sub>Python · FastAPI · scikit-learn · TF-IDF · HTML · CSS · JavaScript · Vercel</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>02 · NoteMind Web</h3>
      <p><strong>AI study notebook powered by retrieval</strong></p>
      <p>
        A browser-based study assistant for adding notes and documents, asking questions
        about their contents and inspecting the source snippets used to form an answer.
        It combines a Flask API with the Google Gemini API.
      </p>
      <p><strong>Implemented</strong></p>
      <ul>
        <li>Document and image text extraction.</li>
        <li>Chunking, embeddings and similarity-based retrieval.</li>
        <li>Answers grounded in retrieved note sections, with source snippets.</li>
        <li>Study aids including summaries, quizzes and flashcards.</li>
      </ul>
      <p align="center">
        <code>Documents</code> → <code>Extract</code> → <code>Chunk</code> →
        <code>Retrieve</code> → <code>Answer + Sources</code>
      </p>
      <p>
        <a href="https://note-mind-web.vercel.app/"><strong>Live demo ↗</strong></a>
        &nbsp;·&nbsp;
        <a href="https://github.com/balushetty07/NoteMind-Web"><strong>Source code ↗</strong></a>
      </p>
      <p><sub>Python · Flask · Google Gemini API · Retrieval-Augmented Generation · HTML · CSS · JavaScript · Vercel</sub></p>
      <p><sub>Project scope: a student-built learning prototype. AI-generated content can be incomplete or incorrect, so important answers should be checked against the original notes.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 · Pixel-Level Video Privacy</h3>
      <p><strong>MATLAB video preprocessing and analysis</strong></p>
      <p>
        A MATLAB project exploring the preprocessing stages for a proposed pixel-level
        video privacy and encryption pipeline. The completed baseline covers frame
        extraction, RGB/YCbCr analysis, image reconstruction, luminance statistics and
        frame-to-frame variation.
      </p>
      <p><strong>Measured preprocessing results</strong></p>
      <ul>
        <li>277 video frames analysed.</li>
        <li>RGB → YCbCr → RGB round-trip PSNR: <strong>51.9636 dB</strong>.</li>
        <li>Round-trip MSE: <strong>0.0000063627</strong>.</li>
        <li>Average frame-to-frame mean absolute difference: <strong>15.3137</strong>.</li>
      </ul>
      <p><sub>Current status: preprocessing baseline completed. Person segmentation, encryption/decryption and security evaluation are planned stages; the complete encryption pipeline is not yet implemented.</sub></p>
      <p><a href="https://github.com/balushetty07/VideoEncryptionProject"><strong>Source code ↗</strong></a></p>
      <p><sub>MATLAB · Image processing · Video analysis · MSE · PSNR</sub></p>
    </td>
    <td width="50%" valign="top">
      <h3>04 · NoteMind AI</h3>
      <p><strong>Python RAG study-assistant prototype</strong></p>
      <p>
        An earlier, separate NoteMind implementation that answers questions from
        personal notes using chunked text, embeddings and similarity-based retrieval.
        Answers include the source file and supporting snippet.
      </p>
      <p><strong>Explored</strong></p>
      <ul>
        <li>Top-five chunk retrieval using cosine similarity.</li>
        <li>Source-aware answers and an uncertainty response when notes do not contain the answer.</li>
        <li>OCR support for scanned and handwritten PDFs.</li>
        <li>A small, self-authored 12-question evaluation script.</li>
      </ul>
      <p><a href="https://github.com/balushetty07/NoteMind-AI"><strong>Source code ↗</strong></a></p>
      <p><sub>Python · Google Gemini API · Embeddings · RAG · OCR</sub></p>
      <p><sub>NoteMind AI is a separate prototype; NoteMind Web is the more developed browser-based application.</sub></p>
    </td>
  </tr>
</table>

---

<a id="coursework"></a>

## Coursework & engineering practice

Alongside application projects, I use smaller repositories to practise core ECE and software-development concepts.

| Repository | Focus | Topics / practice |
|---|---|---|
| [MATLAB DSP Lab](https://github.com/balushetty07/matlab-dsp-lab) | Digital Signal Processing | Basic signal operations, Nyquist sampling, DTFT, DFT, IDTFT, IDFT and DFT properties including linearity, periodicity, circular shift and symmetry. |
| [Git & GitHub Practice Lab](https://github.com/balushetty07/git-github-practice) | Version control fundamentals | Repository setup, status, staging, commits, remotes, push/pull, diffs and branch/merge practice. |

<details>
  <summary><strong>Earlier spam-classification iteration</strong></summary>
  <br />
  [Spam Classifier — earlier Streamlit version](https://github.com/balushetty07/spam-classifier) is a separate two-model implementation using TF-IDF, Naive Bayes, Logistic Regression and a Streamlit dashboard. The current three-model FastAPI/Vercel application is maintained in [Spam Guard](https://github.com/balushetty07/spam-guard).
</details>

---

<a id="toolkit"></a>

## Technical toolkit

These are technologies used in my repositories, coursework or current learning. The list represents practical exposure—not a claim of expert-level proficiency in every item.

| Area | Tools and concepts |
|---|---|
| **Programming** | Python · C fundamentals · JavaScript · MATLAB |
| **Machine learning** | scikit-learn · TF-IDF · Naive Bayes · Logistic Regression · MLP · classification metrics |
| **AI applications** | Google Gemini API · embeddings · retrieval-augmented generation · OCR workflows |
| **Web development** | FastAPI · Flask · HTML · CSS · JavaScript · Vercel |
| **Data & engineering** | NumPy · pandas · digital signal processing · image/video processing · MSE · PSNR |
| **Developer tools** | Git · GitHub · VS Code |

---

## Engineering approach

I try to make each project explainable and testable, not just presentable.

<p align="center">
  <strong>UNDERSTAND</strong> &nbsp; → &nbsp;
  <strong>DESIGN</strong> &nbsp; → &nbsp;
  <strong>IMPLEMENT</strong> &nbsp; → &nbsp;
  <strong>EVALUATE</strong> &nbsp; → &nbsp;
  <strong>DOCUMENT</strong>
</p>

That means recording the method, reporting meaningful metrics, identifying limitations and being clear about what is complete versus what remains future work.

---

<a id="activity"></a>

## GitHub activity

<div align="center">
  <img height="170" src="https://github-stats-extended.vercel.app/api?username=balushetty07&show_icons=true&hide_border=true&theme=transparent&rank_icon=github" alt="GitHub contribution statistics" />
  <img height="170" src="https://github-stats-extended.vercel.app/api/top-langs/?username=balushetty07&layout=compact&hide_border=true&theme=transparent&langs_count=8" alt="Most-used repository languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=balushetty07&theme=transparent&hide_border=true" alt="GitHub contribution streak" />
</div>

### Contribution snake

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/balushetty07/balushetty07/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/balushetty07/balushetty07/output/github-snake.svg" />
    <img alt="Animated snake following my GitHub contribution graph" src="https://raw.githubusercontent.com/balushetty07/balushetty07/output/github-snake.svg" width="100%" />
  </picture>
</div>

<p align="center"><sub>Statistics and streak images are provided by external services and may occasionally be delayed or unavailable. The contribution snake depends on the GitHub Actions workflow generating the SVG files in the <code>output</code> branch.</sub></p>

---

## Connect

I'm interested in learning from engineers, collaborating on practical projects and exploring opportunities that connect software with electronics.

<p align="center">
  <a href="https://github.com/balushetty07"><img src="https://img.shields.io/badge/GitHub-Explore%20my%20work-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub profile" /></a>
  <a href="https://www.linkedin.com/in/balushetty07"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn profile" /></a>
</p>

<div align="center">
  <p><strong>Thanks for visiting.</strong></p>
  <p><sub>Building at the intersection of software and electronics — one thoughtful iteration at a time.</sub></p>
  <a href="#top">Back to top ↑</a>
  <br /><br />
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:22C55E,100:0F172A&height=105&section=footer" alt="Green gradient footer" width="100%" />
</div>
