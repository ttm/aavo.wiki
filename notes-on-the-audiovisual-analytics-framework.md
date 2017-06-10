# notes for an audiovisual analytics framework

Processing of data in the SparQL endpoint:
* for data selection
* for processing which can take advantage of the data types.
* for minimizing the transferred data.
* for avoiding data processing overload in the Python server.

Tasks of the Python server:
* Python Server should be a Software As a Service (SAS)?
* Optimized numerical routines in numpy and scipy (BLAS, Fortran).
* Should minimize the processing effort of the Javascript client
(which has to deal with the audiovisual rendering of data and user interface).
* Serving Javascript for the user interface.
* Data IO to both the client and the SparQL endpoint.
* Process each request in a different thread.
Use multithreading when suitable for one request.
* Keeps track of data used by the client to avoid bouncing data back and forth.
* Writes to the SparQL endpoint the data derived from annotations and measuring requested by users (all data?).
* [https://github.com/ttm/linkedOpenSocialDatabase/raw/master/paper.pdf](Translates data uploaded by users to RDF) and:
  - writes to the SparQL endpoint;
  - renders preliminary ontology (OWL), vocabulary (SKOS);
  - renders visualizations of these conceptualizations;
  - try to relate the classes and properties with other ontologies by names and descriptions (strings) or direct relation of classes and properties if RDF is uploaded.

Processing in Javascript:
* Requests to Python any measurements and data.
* Should render images and audio from data received from Python server.
  - Render audio from arbitrary data.
  - Play audiofiles received from server.
  - Ambiance audio playback: Mozart, Aphex Twin, web radio, audio from soundcloud, archive.org or youtube (librevox?).
* Should manage the user interface.
* Should keep the state of the AA session
(user, data items, analysis interfaces activated, settings, data in use, etc).
* Will be done in the client (no node.js, the server should be on Flask or Django, both Python).
* Should allow one to download images, tables, audio and state files.
* Should enable the user to:
  - link data to methods of visualization and analysis.
  - keep a tree of current sessions, with easy forking capabilities.
  - change settings of visualizations and analyses in interactive/real time.
  - Instantiate data items from SparQL queries (LOSD, DBPedia), data.world or uploaded files.
* (maybe, for fun) Allows for setting interface from audio signals (e.g. from mic or audio file).
