Welcome to the edge-segments wiki!

Here you can find information about my segments creator for Garmin Edge 1000 bike computer.

What needs to be done:

- [x] Take a rough look at the Strava API if all necessary information can be obtained
- [x] Register an Strava application
- [x]  Take a rough look at the Garmin Segments file
- [x] Make a deeper inspection on the Segments file
  - [x] Analyze and document all fit file entries ([[see this|Segments FIT File Structure ]])
- [x] Write a sample Segment File generator for some dummy data
- [ ] Get OAuth working to communicate with Strava **(currently placed back; I'm using my personal token to get all public information)**
- [x] Get segment information from Strava
  - [x] Retrieve Metadata
  - [x] Retrieve GPS-Track
  - [X] Retrieve "competitor" GPS-Track/timing.
- [x] Simplify GPS-Track for Segment **(not needed, this is done by strava)**
- [x] Find/Create timings for opponents matching the simplified GPS-Track
    