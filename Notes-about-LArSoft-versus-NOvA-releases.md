The nutools suite was created by NOvA, but is used by both LArSoft and NOvA.

NOvA uses the nu distribution bundles on SciSoft.  LArSoft uses the nulite distribution bundles.

Historically, we have maintained separate branches for NOvA and LArSoft, with either one using the head of develop at times.  We are now merging the two branches as much as possible so that the head of develop can be used for both efforts.  

Repositories in the distribution bundles:
- https://github.com/NuSoftHEP/nugen
- https://github.com/NuSoftHEP/nutools
- https://github.com/NuSoftHEP/nug4
- https://github.com/NuSoftHEP/nusimdata
- https://github.com/NuSoftHEP/nuevdb
- https://github.com/NuSoftHEP/nufinder
- https://github.com/NuSoftHEP/nurandom
  - only used by LArSoft

Changes:
- use nusimdata      v1_29_02
  - the Modules subdirectory has been removed
  - all Modules are now in nufinder
