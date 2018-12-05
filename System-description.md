
## Overview

ACCESS-OM2 is an global coupled model with dynamic ocean (MOM v5.1) and ice (CICE v5.2) components and a static or file based atmosphere called YATM. There is no land surface and river-runoff is prescribed. The models exchange coupling fields using the OASIS3-MCT (v2.0) coupler.

MOM and CICE are flexible models designed to be used in a variety of applications, for example MOM is part of the GFDL CM3 model and CICE is used by the NCAR CESM model. To this end, in both cases, the model design consists of 'core' and 'driver' code. Major additions to MOM and CICE are generally confined to the ACCESS-OM2 driver within each model. In some cases it has been necessary to modify the core code as well. In the case of MOM all ACCESS-OM2 changes are pushed upstream and eventually become part of official repository. In the case of CICE a fork of the official repository is maintained. Any new bugfixes or changes to the official CICE repository are back-ported into the local fork.

Within the ACCESS-OM2 drivers the libaccessom2 libarary is used to acheive common tasks across models and simplify the OAISIS3-MCT interface. The diagram below outlines how all of these parts fit together.

[[https://github.com/OceansAus/access-om2/blob/master/doc/static/ACCESSOM2_System_Architecture.png|alt="ACCESS-OM2 System Architecture"]]

## Coupling strategy

## Model load balancing

## CICE block distribution

## Build system

