So, as of right now, you can
1. view zones & zone data
2. edit master & native zones
3. maintain DNSSEC keys
4. perform key rollovers with simply button presses for KSK & ZSK, but not CSK (yet)
5. add & remove zones (maser, slave & native)
6. search the database
7. view (but not edit) meta data

Jobs left currently on the to-do

1. edit meta data
2. CSK rollover
3. finish the code for signing a zone

There's also some more validation and I want to tidy up the zone-add function, but def getting there. 