Welcome to the Transcribe wiki!

This software was developed when a client posed the following problem.

1. We took a bunch of surveys written on paper in the field where there is no or unreliable internet access.
2. We need to get the results into my Stata box back in the states.  
3. I hate creating huge, hard to use Excel files for each different survey for our team to transcribe the documents
4. My huge, hard to use Excel files are not user friendly and is prone to producing bad data.

This project works in conjunction with an open-source project called [PHP Desktop](https://code.google.com/p/phpdesktop/) which when run creates a mini PHP server on practically any personal computer with no setup required.  I have created a series of PHP files which can be configured to present a browser based survey that stores data into a SQL lite database and ultimately exports a pipe-delimited (because it's the best!).CSV file.