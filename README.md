# latex-machine

A minimal Docker image to compile LaTeX sources into PDF.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running
- Your user in the `docker` group (to run without `sudo`)

## Build the image

From the repository root:

```bash
docker build -t latex-machine .
```

This only needs to be done once, or after modifying the `Dockerfile`.

## Compile a LaTeX file

```bash
./generate_pdf <file.tex>
```

The output PDF is written next to the source file.

**Example:**

```bash
./generate_pdf example.tex
# produces example.pdf in the same directory
```

## Notes

- Compilation runs with `-interaction=nonstopmode`, so it never hangs waiting for input on errors. Check the output log for details if the PDF is not produced.
- Only the directory containing the `.tex` file is mounted into the container, so all included files (images, bibliography, etc.) must be relative to it.
- For documents requiring multiple passes (e.g. for a table of contents), run `generate_pdf` twice.
