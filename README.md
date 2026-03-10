# SAGE-Data

This repository contains the participant data used for analysis in the SAGE project.

## Repository Structure

The main dataset is stored in the `Data/` folder and is organized by participant:

- `Data/P1`
- `Data/P2`
- `Data/P3`
- `Data/P4`

Each participant folder contains the files used for that participant’s analysis.

## Session Organization

Some participants completed the study in multiple recording segments, so their data is split by session:

- **P1**: 3 sessions
- **P2**: 2 sessions
- **P3**: 1 session
- **P4**: 1 session

This session-based structure preserves the original collection flow and makes it easier to analyze each recording period separately.

## File Types

Each participant folder contains up to three main file types:

### 1. Hand Tracking Files
Example:
- `P1_Hand_Tracking_Session_1.csv`
- `P3_Hand_Tracking.csv`

These files contain frame-level hand tracking data recorded during the interaction task. They are used to analyze hand motion over time and to support intent and interaction modeling.

### 2. Letterboard Button Pose Files
Example:
- `P1_LetterboardButton_Poses_Session_1.csv`
- `P3_LetterboardButton_Poses.csv`

These files contain the spatial state of the virtual letterboard buttons over time.

The columns begin with a shared timestamp and then store pose information for each button from **A** to **Z**. For each button, the file includes:
- position: `_pos_x`, `_pos_y`, `_pos_z`
- rotation: `_rot_x`, `_rot_y`, `_rot_z`, `_rot_w`
- scale: `_scale_x`, `_scale_y`, `_scale_z`

Example columns:
- `timestamp`
- `A_pos_x`, `A_pos_y`, `A_pos_z`
- `A_rot_x`, `A_rot_y`, `A_rot_z`, `A_rot_w`
- `A_scale_x`, `A_scale_y`, `A_scale_z`
- ...
- `Z_pos_x`, `Z_pos_y`, `Z_pos_z`
- `Z_rot_x`, `Z_rot_y`, `Z_rot_z`, `Z_rot_w`
- `Z_scale_x`, `Z_scale_y`, `Z_scale_z`

These files are used to reconstruct the spatial layout of the letterboard during playback and analysis.

### 3. Taps Files
Example:
- `P1_Taps_Session_1.csv`
- `P3_Taps.csv`

These files store the recorded tap events.

Columns:
- `timestamp`: event time in milliseconds
- `letter`: the tapped letter

These files are used as the event-level interaction record and are aligned with the hand tracking and letterboard pose streams during analysis.

## Naming Convention

File names follow a participant-first naming pattern:

- `P#_Hand_Tracking...`
- `P#_LetterboardButton_Poses...`
- `P#_Taps...`

For participants with multiple recording segments, the session number is appended:

- `_Session_1`
- `_Session_2`
- `_Session_3`

This makes it easy to identify:
- the participant
- the data modality
- the recording session

## Purpose of the Data

These files are used for participant-level analysis in SAGE, including:

- replaying interactions over time
- aligning hand movement with recorded taps
- reconstructing button locations during each session
- analyzing intended versus observed interactions
- supporting missed-interaction and intent-prediction research

## Notes

- P1 and P2 have multiple session files because their recordings were split across breaks.
- P3 and P4 currently have single-session files.
- The repository is organized so that all files required for each participant’s analysis are kept together in one place.
