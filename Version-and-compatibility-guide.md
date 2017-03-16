# Version and compatibility guide

To run varnishevent, you need to pick the version that is compatible with your version of Varnish. The releases and branches in the repository distinguish the varnishevent versions that are required for the various Varnish versions. To make sure, check the REQUIREMENTS section in ``README.rst``.

varnishevent version numbering is similar to, but not exactly the same as the Varnish versions. varnishevent version numbers correspond to tags in the git repo (and are shown by the ``-V`` option). The required Varnish versions are named by the git branches.

| Varnish versions | varnishevent version | varnishevent repo tag  | varnishevent repo branch |
|----------------------|---------------------------|------------------------------|---------------------------------|
| 4.0.3, 4.0.4             | 4.1.1                              |  4.1.1                                   | varnish-4.0                           |
| 4.1.0 - 4.1.2           | 4.1.2                               |  4.1.2                                  | varnish-4.1.0-4.1.2              |
| 4.1.3, 4.1.4             | 4.1.3                              |  4.1.3                                  | varnish-4.1.3-4.1.4              |
| 5.0.0                        | 5.0.0                              | 5.0.0                                   | varnish-5.0.0                        |
| 5.1.0 - 5.1.1                        | 5.1.0                              | 5.1.0                                   | varnish-5.1.0                        |
| trunk                       | trunk                            | none                                  | master                                   |

The code in the current varnishevent master branch is compatible with Varnish trunk versions built from the master branch since Varnish version 5.1.

For a version of varnishevent that is compatible with Varnish 3.x, see the repo at https://code.uplex.de/uplex-varnish/varnishevent3 (that is actually a patched version of the whole Varnish distribution, in which varnishevent is included as one of the binaries).

There is no version of varnishevent that is compatible with Varnish 4.0.0 through 4.0.2. If you need to run Varnish 4.0, you should upgrade to 4.0.4 (and use varnishevent v4.1.1).

varnishevent version 4.1.0 is superseded by 4.1.1, which is a maintenance release, so you should use 4.1.1 if you are running Varnish 4.0.3 or 4.0.4.