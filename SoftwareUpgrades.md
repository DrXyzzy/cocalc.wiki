This page contains notes about new software upgrades.

## 2018-09-01

* (new) stapler python tool, a successor of pdftk (which is discontinued) -- https://github.com/hellerbarde/stapler

* (new) julia 0.7 upgrade: either keep the existing 0.6 line, or select 0.7

  * (old) you can still select a 0.6 kernel or run julia-0.6
  * for 0.7, only a few global libraries installed, i.e. those where precompiling works without errors
  * upon opening a jupyter file, you have to explicitly select the version

*  (upd) isochrones library: upgraded, and primarily updated a lot of datasets into $ISOCHRONES for dartmouth, but also some for "mist" -- https://isochrones.readthedocs.io/en/latest/

* (fix) no man/doc pages were installed. this is fixed now.

* (new) giac wrapper script to expose sage's binary globally in $EXT/bin/giac. Therefore cocalc  provides giac again. https://www-fourier.ujf-grenoble.fr/~parisse/giac.html

* (enh) web client: tightening browser requirements to inform affected users about https://bugzilla.mozilla.org/show_bug.cgi?id=1453204 

* (exp) experimental support for LEAN -- https://leanprover.github.io/
