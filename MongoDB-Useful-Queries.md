# MongoDB Useful Queries

Get all Tweets detected as Catalan:

    db.twitterStatus.find ( { "language_detections.language": "ca" } )


Get a list of all the tweet languages and the number of tweets for each one:

    db.twitterStatus.aggregate( { "$group": { "_id": "$lang", "count": { "$sum": 1 } } } )


Remove all tweets with a specific language:

    db.twitterStatus.remove ( { "lang": "ja" } )


Remove specific fields from all the tweet documents:

    db.twitterStatus.update ( {}, {$unset: { contributors: "", truncated: "", is_quote_status: "", in_reply_to_status_id: "", in_reply_to_screen_name: "", in_reply_to_user_id: "", favorited: "", in_reply_to_user_id_str: "", filter_level: "", in_reply_to_status_id_str: "" } }, {multi: true} )

    db.twitterStatus.update ( {}, {$unset: { "user.profile_use_background_image": "", "user.default_profile_image": "", "user.verified": "", "user.profile_image_url_https": "", "user.profile_sidebar_fill_color": "", "user.profile_text_color": "", "user.profile_sidebar_border_color": "", "user.id_str": "", "user.profile_background_color": "", "user.profile_background_image_url_https": "", "user.utc_offset": "", "user.profile_link_color": "", "user.profile_image_url": "", "user.following": "", "user.profile_background_image_url": "", "user.profile_background_tile": "", "user.notifications": "", "user.created_at": "", "user.contributors_enabled": "", "user.protected": "", "user.default_profile": "", "user.is_translator": ""} }, {multi: true} )


