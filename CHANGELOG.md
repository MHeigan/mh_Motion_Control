# Changelog -- mh_Motion_Control

## 1.2.2 -- December 2026

Works with HeadONE firmware 1.10, and carries on after a battery change.

### New
- Works with HeadONE firmware 1.10, the current update in the edelkrone app: the
  tilt limits follow the way the units report their angle, linked or on their
  own.
- After a battery change, only the level needs setting again: level the camera
  and press SET LEVEL, and the lowest and highest tilt follow it. The TILT row
  shows SET LEVEL... until then.
- MOTION keys, RESUME and RETURN TO START on the TURNTABLE tab, and RESUME A
  STOPPED PANORAMA carry on after a battery change. The tool asks whether a head
  was turned meanwhile; if one was, it says what to set again.
- Help -> How do I... -> Carry on after a battery change.

### Improved
- SET LEVEL keeps the lowest and highest tilt and moves them with the level.
- SET LEVEL, SET LOWEST and SET HIGHEST take a steady reading of the tilt head
  first, which is closer on a linked rig.
- Long joystick and MOTION moves on a linked rig run through to the end.
- A linked rig uses the tilt head's own Precision Tuning results with the new
  firmware too.
- The log says when the tilt limits are not set, and suggests Precision Tuning
  after a HeadONE firmware update.

## 1.2.1 -- December 2026

A new camera choice, mh_Tether, and RESHOOT LAST.

### New
- Camera: mh_Tether, on the TURNTABLE, MOTION, PANORAMA and FOCUS STACK tabs.
  mh_Tether, the free companion app, fires Nikon and Canon EOS cameras over USB
  and shows every photo with a histogram, focus peaking, zebra and clipping,
  while this tool runs the rig; each photo comes back for the preview, logs,
  sidecars and exports as before. It also steps the shutter for HDR panoramas.
  CHECK and START open mh_Tether when it isn't running (the first time, it may
  ask where mh_Tether is). Help -> Get mh_Tether opens the tools page.
- RESHOOT LAST, beside STOP (or right-click the newest photo): during a run, the
  rig goes back to the last photo's position and takes it again. The photo, its
  log row, its XMP sidecar, its thumbnail and a panorama's project entries are
  put in place of the first one, which is kept in a replaced folder; then the
  run carries on. Works on TURNTABLE, PANORAMA (the whole bracket), FOCUS STACK
  and MOTION in stop motion or a step timelapse, also while a run waits for
  CONTINUE. With the shutter cable, Import Card Photos uses the newer photo.
- Help -> How do I... -> See a histogram, focus peaking and zebra on every
  photo (mh_Tether).

### Improved
- Check for Updates at Start now looks at every start and reports a new release
  straight away, also when it is published later the same day. Ticking the
  option checks at once; a new version is shown again at most once a day.
- Faster replies from digiCamControl on many Windows PCs.
- Gentler on digiCamControl: while a photo arrives, it is watched for in the
  folder and digiCamControl is asked far less often, which keeps digiCamControl
  running through long sessions.
- Copes with an occasional unreadable reply from digiCamControl: settings are
  asked again, and a photo whose confirmation could not be read is still waited
  for.
- A photo is only taken as the new one when it really is.

## 1.2.0 -- December 2026

Shoot without a USB cable to the camera.

### New
- Camera: edelkrone shutter cable, on the TURNTABLE, MOTION, PANORAMA and FOCUS
  STACK tabs. The units fire the camera through a shutter release cable plugged
  into their camera port (on a linked rig, the pan head's or the slider's); the
  photos stay on the camera's card. CHECK takes a test photo, and After each
  photo sets the time for the exposure and for the camera to save it.
- File -> Import Card Photos: matches the photos on the card (or copied from
  it) to their shots by the time they were taken -- the camera's clock may be
  set differently from the PC's -- and copies them into the session under the
  run's names. The logs and sidecars name them, backlit photos go to backlit,
  and a panorama's PTGui and Hugin projects are written again. A shot the
  camera did not take is named; the others still match their own photos.
- PHOTOGRAMMETRY says when a session's photos are still on the card.

### Improved
- The window opens cleanly: it fades in once it is ready, without a white
  flash or a small window showing first.
- Each Use as role belongs to one HeadONE: choosing a role another head has
  swaps the two, so every connected head is used.

## 1.1.1 -- December 2026

A small update with polish for focus stacking, turntable rings and camera
messages.

### Improved
- FOCUS STACK is ready the moment the slider connects: START FOCUS STACK,
  RESUME and the near / far buttons are available straight away, and the plan
  updates whenever units connect or disconnect.
- TURNTABLE: the CHECK RINGS button names the right ring from the start, with
  any number of rings.
- When the camera does not deliver a photo, the message now says so plainly and
  suggests checking the camera battery first.

## 1.1.0 -- November 2026

The first public release. mh_Motion_Control turns edelkrone HeadONE and SliderONE units
into a capture rig you can measure and repeat on Windows: turntable spins and
photogrammetry, panoramas and HDRI, timelapse, stop motion, smooth real-time
video moves and focus stacks -- with every photo recorded at the position it was
actually taken.

### New -- Your gear as one rig
- Scan and connect with unit cards: tick the units you want and leave the rest
  free for the phone app.
- Link the pan head, slider and tilt head as one rig, as in the edelkrone app:
  every move of the rig starts and ends together.
- "Use as" sets a HeadONE as Turntable, Pan or Tilt -- and the TURNTABLE and
  PANORAMA tabs offer to change it when they need to. Give each unit a name of
  your own, shown in this tool only, with Restore original name. Both are
  remembered.
- Status strip with every unit's battery level; mute the units' beeps.
- RIG CONTROL (Ctrl+J): the joysticks and the stored positions in a small
  window that stays over every tab.
- Stored positions P1-P6 -- the same keyposes the edelkrone app uses: click to
  go there, SET to store, right-click to clear.
- MOVE BY / MOVE TO for exact moves, ZERO for any readout, and UNWIND to turn a
  wound-up camera cable back the way it came.
- Tilt limits taught by hand, so the lens and cable always stay clear of the
  rig -- on every tab.
- STOP and Esc halt all motion, from any tab or window.

### New -- Precision Tuning
- A short automatic routine learns how your units move with your camera and
  lens mounted, so every precise move lands where it should. Results in plain
  words, with Copy Results.

### New -- Turntable capture
- Any number of positions per turn and several photos per position, Precise or Fast.
- Rings: the tilt HeadONE and the SliderONE change the camera angle and height
  between rings, with alternate directions so cables never wind up.
- Set the first ring's tilt by value or from where the camera points; the plan
  lists every ring's tilt, and CHECK RINGS shows each ring's framing.
- RESUME after a stop, and RETURN TO START the way the turntable came.
- Camera by digiCamControl (USB) or a watch folder for any camera brand.
- An XMP sidecar per photo and a CSV log per session.

### New -- Photogrammetry
- PLAN A CAPTURE sets the turntable capture up for photogrammetry, with an
  optional backlit pass for clean masks.
- Camera positions for every photo from the turntable angle, tilt and slider.
- Export for RealityCapture / RealityScan, Agisoft Metashape and COLMAP, with
  masks, plus a spin viewer: one HTML page you can share.
- Shot RAW? COLMAP gets the full-size JPEG from each Nikon or Canon RAW file,
  or the photos you developed yourself.
- The COLMAP script also writes point clouds (.ply) for use in a professional
  modelling app, and a README explains each file.
- After an export, the mask preview shows one of the masks for checking.
- HOW IT WORKS explains the tab step by step.

### New -- Motion
- Keys are the stored positions: K1 = P1, K2 = P2 ... set from the rig with
  SET START HERE, SET END HERE and ADD KEY.
- Graph editor with Bezier ease in / out, Smooth or Linear per key; drag keys to
  retime them, with Undo (Ctrl+Z).
- Scrub the playhead and let the rig follow it, then ADD KEY for an in-between
  key.
- Real-time moves played by the units' own smooth motion, timed to the keys;
  PREVIEW MOVE learns each rig's timing, STRETCH spreads a move the gear cannot
  keep up with.
- Timelapse (step and shoot, or one continuous move), planned like an
  intervalometer: a shoot time and an interval in h:mm:ss -- three hours, a
  photo every five minutes -- or a clip length or a number of frames. The keys
  read as times into the shoot, and the photos come on a steady clock from the
  first one.
- Stop motion with a CONTINUE before every frame; PREVIEW MOVE plays the path
  first.

### New -- Panorama and HDRI
- A spherical grid from focal length, sensor, mounting and overlap, for
  rectilinear, full-frame fisheye and circular fisheye lenses.
- A map of the sphere shaded by how many frames see each spot: overlap and
  gaps at a glance.
- Rows: Auto covers what the tilt limits allow, or choose 1 to 5 rows centred
  where the camera points.
- Zenith and nadir shots that respect the tilt limits.
- 3, 5, 7 or 9 bracketed exposures per position, shutter speed only -- stepped
  by the tool or by the camera's own AEB / BKT.
- PTGui (Papywizard) and Hugin projects with every frame in place.

### New -- Focus stacking
- The slider as a macro rail: SET NEAR HERE and SET FAR HERE by hand while
  watching the live view, GO TO NEAR / FAR to check the focus at both ends.
- The step worked out from the lens (magnification, aperture, sensor and
  overlap), typed in millimetres, or set by the number of photos.
- Every step moves the same way, settles and takes a photo; photos numbered
  from near to far, each with the slider position in its XMP sidecar.
- The plan line gives the working aperture, the diffraction blur and the
  sharpest aperture, and lists the photos each aperture needs.
- RESUME A STOPPED STACK carries on after a flat camera battery or STOP, in
  the same folder, from the next photo.

### New -- Help and updates
- Help -> How do I...: short answers for every kind of shoot.
- A tooltip on every button, tick box and field.
- A log file for each day in Documents -> mh_tools -> mh_motion_control_logs
  (Help -> Open Log Folder).
- Help -> Check for Updates, and an optional check once a day at start.

Earlier versions were test builds and were not published.
# Changelog -- mh_Motion_Control

## 1.2.1 -- December 2026

A new camera choice, mh_Tether, and RESHOOT LAST.

### New
- Camera: mh_Tether, on the TURNTABLE, MOTION, PANORAMA and FOCUS STACK tabs.
  mh_Tether, the free companion app, fires Nikon and Canon EOS cameras over USB
  and shows every photo with a histogram, focus peaking, zebra and clipping,
  while this tool runs the rig; each photo comes back for the preview, logs,
  sidecars and exports as before. It also steps the shutter for HDR panoramas.
  CHECK and START open mh_Tether when it isn't running (the first time, it may
  ask where mh_Tether is). Help -> Get mh_Tether opens the tools page.
- RESHOOT LAST, beside STOP (or right-click the newest photo): during a run, the
  rig goes back to the last photo's position and takes it again. The photo, its
  log row, its XMP sidecar, its thumbnail and a panorama's project entries are
  put in place of the first one, which is kept in a replaced folder; then the
  run carries on. Works on TURNTABLE, PANORAMA (the whole bracket), FOCUS STACK
  and MOTION in stop motion or a step timelapse, also while a run waits for
  CONTINUE. With the shutter cable, Import Card Photos uses the newer photo.
- Help -> How do I... -> See a histogram, focus peaking and zebra on every
  photo (mh_Tether).

### Improved
- Check for Updates at Start now looks at every start and reports a new release
  straight away, also when it is published later the same day. Ticking the
  option checks at once; a new version is shown again at most once a day.
- Faster replies from digiCamControl on many Windows PCs.
- Gentler on digiCamControl: while a photo arrives, it is watched for in the
  folder and digiCamControl is asked far less often, which keeps digiCamControl
  running through long sessions.
- Copes with an occasional unreadable reply from digiCamControl: settings are
  asked again, and a photo whose confirmation could not be read is still waited
  for.
- A photo is only taken as the new one when it really is.

## 1.2.0 -- December 2026

Shoot without a USB cable to the camera.

### New
- Camera: edelkrone shutter cable, on the TURNTABLE, MOTION, PANORAMA and FOCUS
  STACK tabs. The units fire the camera through a shutter release cable plugged
  into their camera port (on a linked rig, the pan head's or the slider's); the
  photos stay on the camera's card. CHECK takes a test photo, and After each
  photo sets the time for the exposure and for the camera to save it.
- File -> Import Card Photos: matches the photos on the card (or copied from
  it) to their shots by the time they were taken -- the camera's clock may be
  set differently from the PC's -- and copies them into the session under the
  run's names. The logs and sidecars name them, backlit photos go to backlit,
  and a panorama's PTGui and Hugin projects are written again. A shot the
  camera did not take is named; the others still match their own photos.
- PHOTOGRAMMETRY says when a session's photos are still on the card.

### Improved
- The window opens cleanly: it fades in once it is ready, without a white
  flash or a small window showing first.
- Each Use as role belongs to one HeadONE: choosing a role another head has
  swaps the two, so every connected head is used.

## 1.1.1 -- December 2026

A small update with polish for focus stacking, turntable rings and camera
messages.

### Improved
- FOCUS STACK is ready the moment the slider connects: START FOCUS STACK,
  RESUME and the near / far buttons are available straight away, and the plan
  updates whenever units connect or disconnect.
- TURNTABLE: the CHECK RINGS button names the right ring from the start, with
  any number of rings.
- When the camera does not deliver a photo, the message now says so plainly and
  suggests checking the camera battery first.

## 1.1.0 -- November 2026

The first public release. mh_Motion_Control turns edelkrone HeadONE and SliderONE units
into a capture rig you can measure and repeat on Windows: turntable spins and
photogrammetry, panoramas and HDRI, timelapse, stop motion, smooth real-time
video moves and focus stacks -- with every photo recorded at the position it was
actually taken.

### New -- Your gear as one rig
- Scan and connect with unit cards: tick the units you want and leave the rest
  free for the phone app.
- Link the pan head, slider and tilt head as one rig, as in the edelkrone app:
  every move of the rig starts and ends together.
- "Use as" sets a HeadONE as Turntable, Pan or Tilt -- and the TURNTABLE and
  PANORAMA tabs offer to change it when they need to. Give each unit a name of
  your own, shown in this tool only, with Restore original name. Both are
  remembered.
- Status strip with every unit's battery level; mute the units' beeps.
- RIG CONTROL (Ctrl+J): the joysticks and the stored positions in a small
  window that stays over every tab.
- Stored positions P1-P6 -- the same keyposes the edelkrone app uses: click to
  go there, SET to store, right-click to clear.
- MOVE BY / MOVE TO for exact moves, ZERO for any readout, and UNWIND to turn a
  wound-up camera cable back the way it came.
- Tilt limits taught by hand, so the lens and cable always stay clear of the
  rig -- on every tab.
- STOP and Esc halt all motion, from any tab or window.

### New -- Precision Tuning
- A short automatic routine learns how your units move with your camera and
  lens mounted, so every precise move lands where it should. Results in plain
  words, with Copy Results.

### New -- Turntable capture
- Any number of positions per turn and several photos per position, Precise or Fast.
- Rings: the tilt HeadONE and the SliderONE change the camera angle and height
  between rings, with alternate directions so cables never wind up.
- Set the first ring's tilt by value or from where the camera points; the plan
  lists every ring's tilt, and CHECK RINGS shows each ring's framing.
- RESUME after a stop, and RETURN TO START the way the turntable came.
- Camera by digiCamControl (USB) or a watch folder for any camera brand.
- An XMP sidecar per photo and a CSV log per session.

### New -- Photogrammetry
- PLAN A CAPTURE sets the turntable capture up for photogrammetry, with an
  optional backlit pass for clean masks.
- Camera positions for every photo from the turntable angle, tilt and slider.
- Export for RealityCapture / RealityScan, Agisoft Metashape and COLMAP, with
  masks, plus a spin viewer: one HTML page you can share.
- Shot RAW? COLMAP gets the full-size JPEG from each Nikon or Canon RAW file,
  or the photos you developed yourself.
- The COLMAP script also writes point clouds (.ply) for use in a professional
  modelling app, and a README explains each file.
- After an export, the mask preview shows one of the masks for checking.
- HOW IT WORKS explains the tab step by step.

### New -- Motion
- Keys are the stored positions: K1 = P1, K2 = P2 ... set from the rig with
  SET START HERE, SET END HERE and ADD KEY.
- Graph editor with Bezier ease in / out, Smooth or Linear per key; drag keys to
  retime them, with Undo (Ctrl+Z).
- Scrub the playhead and let the rig follow it, then ADD KEY for an in-between
  key.
- Real-time moves played by the units' own smooth motion, timed to the keys;
  PREVIEW MOVE learns each rig's timing, STRETCH spreads a move the gear cannot
  keep up with.
- Timelapse (step and shoot, or one continuous move), planned like an
  intervalometer: a shoot time and an interval in h:mm:ss -- three hours, a
  photo every five minutes -- or a clip length or a number of frames. The keys
  read as times into the shoot, and the photos come on a steady clock from the
  first one.
- Stop motion with a CONTINUE before every frame; PREVIEW MOVE plays the path
  first.

### New -- Panorama and HDRI
- A spherical grid from focal length, sensor, mounting and overlap, for
  rectilinear, full-frame fisheye and circular fisheye lenses.
- A map of the sphere shaded by how many frames see each spot: overlap and
  gaps at a glance.
- Rows: Auto covers what the tilt limits allow, or choose 1 to 5 rows centred
  where the camera points.
- Zenith and nadir shots that respect the tilt limits.
- 3, 5, 7 or 9 bracketed exposures per position, shutter speed only -- stepped
  by the tool or by the camera's own AEB / BKT.
- PTGui (Papywizard) and Hugin projects with every frame in place.

### New -- Focus stacking
- The slider as a macro rail: SET NEAR HERE and SET FAR HERE by hand while
  watching the live view, GO TO NEAR / FAR to check the focus at both ends.
- The step worked out from the lens (magnification, aperture, sensor and
  overlap), typed in millimetres, or set by the number of photos.
- Every step moves the same way, settles and takes a photo; photos numbered
  from near to far, each with the slider position in its XMP sidecar.
- The plan line gives the working aperture, the diffraction blur and the
  sharpest aperture, and lists the photos each aperture needs.
- RESUME A STOPPED STACK carries on after a flat camera battery or STOP, in
  the same folder, from the next photo.

### New -- Help and updates
- Help -> How do I...: short answers for every kind of shoot.
- A tooltip on every button, tick box and field.
- A log file for each day in Documents -> mh_tools -> mh_motion_control_logs
  (Help -> Open Log Folder).
- Help -> Check for Updates, and an optional check once a day at start.

Earlier versions were test builds and were not published.
