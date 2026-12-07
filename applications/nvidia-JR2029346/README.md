# NVIDIA, JR2029346

Senior Software Engineer, Nix Packaging and Release Automation (Kitmaker):
https://nvidia.wd5.myworkdayjobs.com/en-US/NVIDIAExternalCareerSite/job/Senior-Software-Engineer--Nix-Packaging-and-Release-Automation_JR2029346

| file | what |
|---|---|
| `CV-Daniel-Herrera-NVIDIA-JR2029346.md` | the CV written for this posting: `CV-Daniel-Herrera.md` ordered for it, with cuda-release-lab first and the upstream Nix work named, each with its link |
| `Cover-Letter-Daniel-Herrera-NVIDIA-JR2029346.md` | the cover letter, one page |

The lab the two point to: https://cuda-release-lab.hhefesto.dev
(https://github.com/hhefesto/cuda-release-lab). Slide 2 of its deck sets the
posting against the lab, slide 17 against the CV.

```sh
nix build .#nvidia        # result/: both as HTML and PDF
nix flake check           # the CV is two pages, the letter one, and both say what they must
nix run .#beautify -- applications/nvidia-JR2029346/CV-Daniel-Herrera-NVIDIA-JR2029346.md applications/nvidia-JR2029346/dist
```

Generated files (`dist/`) are not committed, as with the CV.
