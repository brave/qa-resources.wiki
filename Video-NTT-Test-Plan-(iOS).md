## Feature: Add Video NTT (NTP SI) for Japan region.

* Specs: https://docs.google.com/document/d/171X4IOksd1VrZRRrrLXEPRDmPb90rn9qZ0VH2yspSsA/edit
* Epic: https://github.com/brave/brave-browser/issues/36435

## Scope: 
* iOS only

## Test Cases:

- Video NTT supports portrait mode only. 
- Video is autoplayed with sound muted.
   * 6 seconds for long form.
   * Whole length for short form.
- Ad unit CTA appears when autoplay ends.
- Short form video is less than or equal to 6 seconds in length.
- Long form video is less than 45 seconds in length.
- Timing should be adjustable via Griffin like image NTT.
- Stop keyframe logic


## Deliverables: 

