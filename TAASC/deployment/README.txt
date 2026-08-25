TAASC
Transient Astronomical Anomaly Search & Classification
=======================================================

DEPLOYMENT MODEL
----------------
Checkpoint: taasc_vae_best.pth

Epoch: 29
Latent dimension: 64
Input: 128 x 128 x 1
Parameters: 4,540,225
Validation loss: 0.007810343140070992

MODEL STATUS
------------
Training: COMPLETE
Model verification: PASSED
CPU inference: PASSED
Retraining required: NO

MODEL OUTPUT
------------
1. 64-dimensional latent representation
2. 128 x 128 reconstructed image
3. Reconstruction error

IMPORTANT
---------
This bundle contains the verified TAASC VAE representation model.

The complete TAASC anomaly-ranking system additionally depends on
the locked statistical/scoring artifacts produced during research.

This deployment bundle does not modify the original research model.
