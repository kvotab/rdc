# Radionuclide Decay Chains

Interactive radionuclide decay chains from ICRP Publication 107 or any release
of ENSDF: pick a radionuclide, see its chain drawn with each branch and
half-life, read the data of every member, and follow how an initial inventory
decays over time, in the chain itself, on a chart and in a table. Pictures,
data and an Excel workbook of it are there to save, and a chain has an address
to send.

**On the web:** <https://kvotab.se/rdc.html>

This repository holds Radionuclide Decay Chains on its own: the page `rdc.html`
and its folder `rdc/`, with the files of the site that they use, at the same
paths as in
[kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io), the
site's own repository. It is made from there by a script, so changes and issues
go there; each commit here names the commit it was made from.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/rdc.html>. [rdc/README.md](rdc/README.md) says
more: what is in the folder, and how to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
