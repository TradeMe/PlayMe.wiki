**AlreadyVetoedTrackVetoRule**<br/>
Cannot veto a track that you have already vetoed.

**ExceededDailyLimitVetoRule**<br/>
Cannot veto a track if you have already reached your daily veto limit.
 	 
**AutoplaySkipRule**<br/>
Autoplay-chosen tracks only require 2 vetoes to skip.

**DefaultSkipRule**<br/>
The number of vetoes required = the greater of the number of likes or the VetoCount config setting.

**OutOfHoursSkipRule**<br/>
Tracks between 6pm and 8am only require 1 veto to skip.

**VetoedByUserWhoQueuedTrackSkipRule**<br/>
Tracks can be vetoed off immediately by the person who queued the track.
 	 
**CannotQueueTrackAlreadyPlayingQueueRule**<br/>
Cannot queue a track that is currently playing.

**CannotQueueTrackDisabledProviderQueueRule**<br/>
Cannot queue a track from a music provider (spotify/soundcloud) that is not currently enabled.

**CannotQueueTrackHasPlayedInTheLastXHoursQueueRule**<br/>
Cannot queue a track that has been played in the last X hours.

**LimitNumberOfTracksQueuedByUserQueueRule**<br/>
A single user cannot have more than X tracks queued at a time.

***

Using the default settings, vetoes would work like this:
<table>
<thead><tr><th><div>Rule</div></th><th><div>Number of vetoes required</div></th></tr></thead>
<tbody>
<tr><td colspan="1">Tracks queued out of hours (&gt;8pm and &lt; 6am)</td><td colspan="1">1</td></tr>
<tr><td colspan="1">Track you queued yourself</td><td colspan="1">1</td></tr>
<tr><td>Tracks chosen by Autoplay</td><td>2</td></tr>
<tr><td colspan="1">If the track has &gt; 3 Likes</td><td colspan="1">The # of Likes it currently has</td></tr>
</tbody></table>