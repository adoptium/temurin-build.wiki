## Project description
An SBOM, or Software Bill of Materials, is an artifact that is created at build time to capture important information about "what went into the build".  This 'SmoothBOM' project will focus on refinements to our Eclipse Temurin SBOM.  The project will involve a fair amount of experimentation to rerun builds with variations of dependencies found using the 'strace' utility, in order to determine what dependencies have an impact on build reproducibility. 

We would like help from an Outreachy intern to verify the Eclipse Temurin SBOM, for example:

- verify our SBOM content is in a valid json format before we publish it using the SBOM CLI tool
- check that the contents of the SBOM are complete enough to reflect our build (with SHAs, tool versions etc) and contain all the information required to reproduce a build (so that it is binary identical)
- adapt an existing or develop a new Jenkins pipeline script to take an SBOM artifact as input, to launch a new build, which would be binary identical to the build that the SBOM originated from

## Project outline

## Participants

Intern: Atuhwera Julian

Mentors: Andrew Leonard, Wen Zhou, Shelley Lambert