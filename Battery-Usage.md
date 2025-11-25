## Note on Tools
I'm not sure if there are any tools made specifically for benchmarking app battery usage in minute detail however I did find a tool made by Google called "Battery Historian". Unfortunately, as Google often does, they've abandoned the project a decade ago, so huge thanks to `@itachi1706` for maintaining up until now and to `@5731la` for hosting an instance so I don't have to host one myself.

## Methodology
The test was done over a period of about 8 hours, 4 of which were with the screen on and fairly heavy network activity. Both apps were closed during the entire testing period meaning that the only battery impact measured should be coming from the background service.

Final note, as the most recent Internet Speed Meter versions don't work for me (part of the reason I made the app), I am using an older version. It would not surprise me if the newer versions actually performed even worse due to increased calling home.

## Results
![Internet Speed Meter battery usage](https://github.com/user-attachments/assets/d2584848-8cca-48a9-9420-095c97fe1c92)
![Traffic Light battery usage](https://github.com/user-attachments/assets/f286c891-9517-4ade-926d-b2262ee91f6f)

## Final comment
Overall, due to rounding the actual efficiency difference is between 7.5x and 4.2x, however due to some intermediate measurements I made during the testing period I believe the actual difference is somewhere around 6-7x.
