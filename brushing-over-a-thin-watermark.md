# Brushing over a thin watermark without smearing the texture

A thin logo or a light date stamp is the easy case on paper and the annoying one in practice, because the fixed area you have to repair is only a few pixels wider than the mark. Most smear comes from three habits: zoomed-out brushing, one long stroke, and repairing the whole band in one pass.

## Zoom first, always

Work at 100% or above. At 25% the brush covers a region ten times larger than the number you selected, and the repair area inevitably includes clean texture you did not need to touch.

## Short strokes, one segment at a time

- Cover the mark from one end and stop.
- Check the result at the same zoom.
- Only then continue with the next segment.

A long stroke that crosses a texture boundary (a shirt seam, a tile grout line, an edge of a plate) will produce a visible line at the crossing because the repair is reading the average of everything inside the area.

## Thin marks over detailed texture

Where the mark sits on a pattern — wooden grain, a brick wall, fabric — the repair area should be barely wider than the stroke itself and short along the mark's direction. If the texture is regular, repair along the run of the pattern rather than across it, so repeated detail lines up.

## Check at a distance before you save

Zoom out to fit, then look at the whole photo rather than the repaired corner. Problems that look invisible at 400% are obvious at 100% viewing size. If a patch stands out, undo it and redo that patch smaller rather than painting over the result.

All of this applies to a local manual repair that only changes pixels inside the selected area: [unwatermark](https://dewatermarknow.com/) opens a JPEG, PNG or WebP in the browser and needs no account, which makes the iterate-and-undo loop short.
