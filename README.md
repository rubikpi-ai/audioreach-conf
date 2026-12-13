# RUBIK Pi 3 AudioReach calibration

This repository publishes board-specific AudioReach calibration for RUBIK Pi 3
on Qualcomm QCS6490. The files are exported together and installed by the Yocto
recipes for the target image.

## Calibration files

The pair is stored in
[`ar-acdb/acdbdata/qcs6490/rubikpi3/`](ar-acdb/acdbdata/qcs6490/rubikpi3/).

- `acdb_cal.acdb` contains the Audio Calibration Database.
- `workspaceFileXml.qwsp` contains the matching AudioReach workspace.

## Yocto integration

The `audioreach-conf_git.bbappend` in `meta-qcom-3rdparty` fetches `main` at
`943557b355e4316b8f36066d38e181ca0588cfe1` and reads the pair from
`ar-acdb/acdbdata/qcm6490/qcm6490_rubikpi3/`. It installs both files under
`/etc/acdbdata/QCS6490_Thundercomm_RubikPi3/`. AudioReach Graph Manager
derives the directory suffix from the ALSA card name
`QCS6490-Thundercomm-RubikPi3`.

This pinned revision has been tested for HDMI playback, 3.5 mm headset playback,
and microphone capture in the `meta-qcom-3rdparty` image.
Later calibration commits `8409292` and `4e53944` add 40-pin ES8316 routing
and move the handset mic to `TERTIARY_MI2S_TX`, respectively.

To adopt the new layout, update the recipe's branch, pinned revision, and source
directory together. Keep the runtime directory used by the image.

For a calibration update, commit both files from the same export. Describe the
hardware and routes covered by the change, and validate the new revision with
the target audio stack before updating the Yocto pin.

## License

The calibration files are distributed under [BSD-3-Clause-Clear](LICENSE).
The `meta-qcom-3rdparty` recipe checks and installs the original
[copyright and license notice](ar-acdb/acdbdata/debian/copyright).
