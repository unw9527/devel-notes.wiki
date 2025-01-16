> [!CAUTION]  
> (Update: 01/25) Use Overleaf if possible. Otherwise, use a Linux machine. The installation of some packages (e.g. rubber) on MacOS sucks.

The official recommendation for tex on MacOS is MacTex, which is an all-in-one distribution. However, the size of MacTex is **over 5GB** in 2023, and it is still growing.

For normal usage, most likely many packages in MacTex will not be used even once, let alone the giant pile of documentations for each of these packages. Then why bother downloading this bulk version?

By directly downloading BasicTex and manually installing the missing packages you need, you are likely to use your Tex within 500MB. And there are not many packages you need to install manually.

## What to do
1. Install BasicTex (just google it -- the url changes over the years). The size is around 90MB in 2023.
1. For missing packages shown during the compilation, search their names on https://ctan.org/. The missing packages can be `.sty` files.
1. Find the source of the package, which is the last directory in the path after "Sources".
1. Run
```text
sudo tlmgr install <PACKAGE NAME>
```
to install the desired package.

That's it.