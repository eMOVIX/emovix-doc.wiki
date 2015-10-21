# MongoDB Useful Queries

Get all Tweets detected as Catalan:

    db.twitterStatus.find ( { "language_detections.language": "ca" } )