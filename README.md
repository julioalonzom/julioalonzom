Data scientist in Germany. My work starts with a loosely defined problem and
real-world data. I work out what to model, agree with the people who will use
it how it will be judged, build it, and iterate until the results hold up.

Outside working hours I do the same in the open, and run the result in
production myself. [Vetera Novis](https://veteranovis.org) is a free online
library of scholastic theology: Latin books printed between 1550 and 1907,
transcribed, translated and reviewed, with AI models doing the reading and
people checking it.

#### One problem, start to finish

1. **The problem.** Early Latin print defeats ordinary OCR: two columns, the
   long ſ, abbreviation marks, notes in the margins, footnotes that run over
   the page. A library that people cite needs the text right.
2. **What "right" means.**
   [lector-bench](https://huggingface.co/datasets/julioalonzom/lector-bench):
   116 pages from 11 books, scored on character error, on passages skipped or
   invented, and on whether footnotes and margin notes survive. A further 249
   pages are held out, and the build fails if a training page shares text
   with a test page.
3. **The model.** [lector](https://github.com/julioalonzom/lector): a 4.5B
   vision-language model fine-tuned on 6,569 pages. The first version scored
   0.031 character error against 0.017 for Gemini 3.8 Flash. The second
   scores 0.016, a statistical tie, after a new base model, higher resolution
   and more data. Training takes two hours on one GPU and costs about $10.
   The [weights](https://huggingface.co/julioalonzom/lector-4b-v2) are public.
4. **The pipeline.** [exscriptor](https://github.com/julioalonzom/exscriptor)
   takes a scanned book to a checked text. A vision model reads each page, a
   second OCR reading flags where the two disagree, existing editions are
   collated as a check, and spelling rules are applied in code. AI agents run
   it from written instructions.
5. **In production.** [veteranovis.org](https://veteranovis.org): Python,
   PostgreSQL and Next.js. Contributors submit, editors review, and readers
   get Latin and English side by side with the scanned page. Coding agents
   write most of the code, behind review and merge checks I designed. The
   transcriptions are published
   [page by page](https://github.com/julioalonzom/vetera-novis-diplomatic)
   under CC BY 4.0.

The subject here is Latin theology. At work it is business data. The steps
are the same.

Models and benchmark: [Hugging Face](https://huggingface.co/julioalonzom)
