# My AI Engineering Path
<!-- Managed by the ai-engineering-from-scratch learning skills.
     Repo: https://github.com/rohitg00/ai-engineering-from-scratch -->

## Mission
Career change: move into an AI engineering role.
Build goal: not sure yet. Decide as the course goes on.

## Placement
- Date: 2026-12-07
- Score: 0/10 (Math & Statistics 0/2, Classical ML 0/2, Deep Learning 0/2, NLP & Transformers 0/2, Applied AI 0/2)
- Entry point: Phase 0: Setup & Tooling (learner choice; quiz placed Phase 1)
- Pace: ~5 h/week

## Path
| Phase | Name | Status | Est. hours |
|-------|------|--------|------------|
| 0 | Setup & Tooling | Do | 16 |
| 1 | Math Foundations | Do | 23 |
| 2 | ML Fundamentals | Do | 26 |
| 3 | Deep Learning Core | Do | 15 |
| 4 | Computer Vision | Do | 27 |
| 5 | NLP — Foundations to Advanced | Do | 30 |
| 6 | Speech & Audio | Do | 18 |
| 7 | Transformers Deep Dive | Do | 14 |
| 8 | Generative AI | Do | 14 |
| 9 | Reinforcement Learning | Do | 13 |
| 10 | LLMs from Scratch | Do | 26 |
| 11 | LLM Engineering | Do | 19 |
| 12 | Multimodal AI | Do | 65 |
| 13 | Tools & Protocols | Do | 76 |
| 14 | Agent Engineering | Do | 55 |
| 15 | Autonomous Systems | Do | 20 |
| 16 | Multi-Agent & Swarms | Do | 28 |
| 17 | Infrastructure & Production | Do | 34 |
| 18 | Ethics, Safety & Alignment | Do | 31 |
| 19 | Capstone Projects | Do | 620 |
| | **Total (Review + Do)** | | **1170** |

## Progress log
| Date | Lesson | Quiz | Note |
|------|--------|------|------|
| 2026-12-07 | 00/01-dev-environment | 3/3 | Built .venv with uv, installed numpy 2.5.5, predicted dot([1,2,3],[1,2,3])=14 correctly. Intel Mac (x86_64): no CUDA/MPS, PyTorch wheels may be unavailable on Py3.13. |
| 2026-12-07 | 00/02-git-and-collaboration | 3/3 | Forked to M-Abdullah-Akbar/ai-engineering-from-scratch, works on `my-progress` (origin=fork, upstream=course). Missed: thought .gitignore untracks already-committed files; needs `git rm --cached`. |
| 2026-12-07 | 00/03-gpu-setup-and-cloud | 3/3 | Machine: i7-4770HQ, 16 GB, Iris Pro (no CUDA/MPS); newest Intel-Mac torch is 2.4.1 (Py≤3.12), so GPU work goes to Colab. Benchmarked 5000² matmul: CPU numpy 0.782s, T4 fp32 0.088s (9x), T4 fp16 0.013s (60x). Predicted the Tensor Core jump correctly. |
| 2026-12-07 | 00/04-apis-and-keys | 3/3 | Ran fake-key call: 401 authentication_error, predicted auth-before-model-validation. Knew key leaks persist in history, but missed that step 1 is revoking the key. No real API key yet (set up in Phase 11). |
| 2026-12-07 | 00/05-jupyter-notebooks | 2/3 | Got hidden-state trap (40 vs 20) right. Predicted numpy 100x, measured 10.6x (8.11 ms vs 768 µs). Missed: %timeit = many runs averaged vs %%time = one run; confused %/%% (line/cell magic) with what they measure. |
| 2026-12-07 | 00/06-python-environments | 2/3 | Cleared %timeit/%%time review in warm-up. Proved isolation: /tmp/np-old numpy 1.26.4 (Py 3.12) vs course .venv numpy 2.5.5 (Py 3.13); knew 1.26.4 has no cp313 wheels. Ran env_setup.sh: all pass, 5 requested -> 20 installed. Missed: why pip+conda mixing breaks. |

## Review queue
- 00/06-python-environments: mixing pip into a conda env breaks it because pip bypasses conda's solver, so conda loses track of what is installed (not a Python-version mismatch). Rule: conda packages first, pip last.
