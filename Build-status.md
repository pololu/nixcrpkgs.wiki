On this page, we will keep track of which versions of nixcrpkgs work with which verions of nixpkgs and nix.

To get the version of nixcrpkgs, run `git log -1` in nixcrpkgs.  To get the version of nixpkgs, run `cat ~/.nix-defexpr/channels/nixpkgs/svn-revision`.  To get the version of nix, run `nix --version`.

2018-09-20:  The latest versions of nixcrpkgs, nixpkgs, and nix all seem to work together.  I ran `support/manage build` to build all the derivations in derivations.txt (except win64 and linux64 ones), and all the builds succeeded.
* nixcrpkgs: 177a645db98089b3ac1afa262ccb447cd988b262
* nixpkgs: 3c95fb13ee6
* nix: 2.1.2
