## User Stories

(Note: TODO means that this is to be described in more detail)

### 1. Upload score
The conductor uploads the music in a music portable format such as MusicXML. It is assumed that other software is used for the creation and editing of the music.
* Upload a new score to be appended to the list of scores
* Upload a score to replace an existing score. It is assumed that the score is edited using other software. The updates are saved by overriding the score on VirtualRehears with the updated local copy of the score.
* Delete a score.

### 2. Specify playback sounds
The conductor link each track in the score with its own playback sound. These can be an artificial sound files such as a MIDI files or recorded sounds such as those generated during a rehearsal. This action should be peformed for each track of the score:
* Specify the score and track for which the playback sound should apply during playback and specify the sound file to be linked to the track.

### 3. Configure score
A artist can configure a selected score for personal playback.
* Select a single track from a list of available tracks in the score (all other tracks are then hidden and muted).
* Optionally select a staff/part to be emphasised for playback. If a staff/part is emphasised for playback, the volume of this staff will be relatively higher than the rest of the music during playback.
* Optionally select a staff/part to be emphasised on the score. If a staff/part is emphasised on the score, the particular staff/part is highlighted on the score using a background colour selected by the user. 
* Optionally select one or more staffs/parts to be muted during playback.
* Optionally select one or more staffs/parts to be hidden in the score display.
* Enable or disable auto-paging. More detail on auto-paging mode can be find in Autopaging Section.
* Indicate a relative tempo for playback. It is assumed that concert tempo is encoded in the master score, yet the user may locally indicate a different overall tempo in terms of a percentage of the master score for the purpose of note-bashing.

### 4. Playback. 
During playback only one full page of the score is shown. In this application we prefer to simulate the situation where the musician is required to perform using a printed score.  
* Start/pause/stop playback
* Navigate to a specific spot in the score while playback is stopped.
* Change the configuration as specified in 3. while playback is stopped.
* Turn the page during playback. All paging options are available even if auto-paging is enabled and overrides any auto-paging.

### 4. Autopaging 
ToDo

### 5. Manual paging options
ToDo
