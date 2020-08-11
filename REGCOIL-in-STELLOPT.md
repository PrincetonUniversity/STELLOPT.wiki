The REGGOIL_STELL branch of the REGCOIL code has been incorporated in the the STELLOPTV2 optimizer.

***

# Compiling

Step 1: Download REGCOIL. Checkout the regcoil_stell branch. Compile code (modify the makefile if req).

Step 2: Download STELLOPT. Checkout the regcoil_updates_2019 branch. Load proper modules and set environment variables. Compile code.


# Input Files

* Namelist Entries

A number of namelist entries enable various features of the REGCOIL code. These are summarized in Table #?.

!-----------------------------------------------------------------------
!          REGCOIL Options
!-----------------------------------------------------------------------
! The RMS current density that is desired. 
  REGCOIL_TARGET_VALUE = 2.82e6

!!! For uniform winding surface separations
!!!  LREGCOIL_WINDING_SURFACE_SEPARATION_OPT = T
!!!  REGCOIL_WINDING_SURFACE_SEPARATION = 1.0
!!!  SIGMA_REGCOIL_WINDING_SURFACE_SEPARATION = 1.0
!!!  TARGET_REGCOIL_CHI2_B = 0.0  SIGMA_REGCOIL_CHI2_B = 1.0  


! For Fourier-series winding surface
! This is the initial winding surface
  REGCOIL_NESCIN_FILENAME = 'nescin.QHS46'
  REGCOIL_NUM_FIELD_PERIODS = 4

! either max_k or rms_kmax_k or rms_k. See 'target_option' in regcoil namelist
REGCOIL_TARGET_VALUE = 4100000.0

! The number of targets can be increased as necessary
target_REGCOIL_MAX_K(1) = 1*4100000.0
sigma_REGCOIL_MAX_K(1) = 1*1000000000.0
target_REGCOIL_RMS_K(1) = 1*2000000.0
sigma_REGCOIL_RMS_K(1) = 1*100000.0
target_REGCOIL_CHI2_B(1) = 1*0.0
sigma_REGCOIL_CHI2_B(1) = 1*0.001
target_REGCOIL_BNORMAL_TOTAL(1:4096) = 4096*0.0
sigma_REGCOIL_BNORMAL_TOTAL(1:4096) = 4096*0.001
target_REGCOIL_MAX_BNORMAL(1) = 1*0.0
sigma_REGCOIL_MAX_BNORMAL(1) = 1*0.001
target_REGCOIL_VOLUME_COIL(1) = 1*20.0
sigma_REGCOIL_VOLUME_COIL(1) = 1*0.5
target_REGCOIL_C2P_DIST_MIN(1) = 1*0.2
sigma_REGCOIL_C2P_DIST_MIN(1) = 1*1e-05
target_REGCOIL_LAMBDA(1) = 1*0.0
sigma_REGCOIL_LAMBDA(1) = 1*1000000000.0
 
! First, make sure modes get turned 'off' for optimization
  LREGCOIL_RCWS_RBOUND_C_OPT(-32:32, -32:32) = F
  LREGCOIL_RCWS_RBOUND_S_OPT(-32:32, -32:32) = F
  LREGCOIL_RCWS_ZBOUND_C_OPT(-32:32, -32:32) = F
  LREGCOIL_RCWS_ZBOUND_S_OPT(-32:32, -32:32) = F



&regcoil_nml
  nlambda = 51
!  lambda_min = 1e-18
!  lambda_max = 1e-11
  ntheta_plasma = 64
  ntheta_coil   = 64
  nzeta_plasma  = 64
  nzeta_coil    = 64
!  mpol_potential = 8
!  ntor_potential = 8
  mpol_potential = 12
  ntor_potential = 12
  general_option = 5
  target_option = 'rms_K'
  geometry_option_plasma = 2
!  load_bnorm = .true.
  load_bnorm = .false.
  bnorm_filename = ''
  
! wout file is dynamically set by stellopt
!  wout_filename = ''

! Use these options for uniform winding surface separation
!  geometry_option_coil=2
! separation is dynamically set by stellopt
!  separation = 0.15

! Use these options for the winding surface variation given by Fourier series
! This tells regcoil that we will be starting from a nescoil input file
geometry_option_coil=3
! This is the initial winding surface
nescin_filename = 'nescin.QHS46'

  net_poloidal_current_Amperes = 0.0
  net_toroidal_current_Amperes = 0.0

  symmetry_option = 1
/


# Output files
Depending on the regcoil options chosen, different output files may be generated.

# Visualization
* MATLAB Tool
* Other Tools

# Examples

* Uniform winding surface separation search

* Fourier winding surface optimization

* Winding surface + Ballooning stability Simultaneous Search

# References
* REGCOIL
* BOOTSJ
* BOOZ_XFORM
* COBRA_VMEC

