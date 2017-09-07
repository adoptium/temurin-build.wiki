TODO Check this for accuracy

There are three major differences between Adopt OpenJDK binaries and Oracle Binaries as of versions OpenJDK 8 and 9 (Java 8 and 9).

1. Font rasteriser (Freetype vs. T2K)
1. Colour management (OpenJDK uses LCMS, Oracle uses Kodak CMM)
1. Graphics renderer (pisces vs. ductus)

As per Oracle's recent statement to open source these remaining components, we expect this gap to disappear over time.