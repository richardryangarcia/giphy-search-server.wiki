Search Giphy API by keyword

# Route 
GET `/api/v1/search`

# Parameters
`q` - Keyword you want to search gifs by

# authentication required
`no`

# successful response example 
` "data": [
        {
            "type": "gif",
            "id": "3rgXBrLlRs4ZlpnVDO",
            "slug": "disney-go-team-air-bud-3rgXBrLlRs4ZlpnVDO",
            "url": "https://giphy.com/gifs/disney-go-team-air-bud-3rgXBrLlRs4ZlpnVDO",
            "bitly_gif_url": "https://gph.is/16xuwbF",
            "bitly_url": "https://gph.is/16xuwbF",
            "embed_url": "https://giphy.com/embed/3rgXBrLlRs4ZlpnVDO",
            "username": "ralph",
            "source": "https://video.disney.com/watch/air-bud-trailer-4be11d48042eac6378a4e61d",
            "rating": "g",
            "content_url": "",
            "source_tld": "video.disney.com",
            "source_post_url": "https://video.disney.com/watch/air-bud-trailer-4be11d48042eac6378a4e61d",
            "is_sticker": 0,
            "import_datetime": "2015-02-08 01:27:12",
            "trending_datetime": "2017-08-01 16:43:17",
            "user": {
                "avatar_url": "https://media2.giphy.com/avatars/ralph/IcA3XYITW4uj.gif",
                "banner_url": "https://media2.giphy.com/headers/ralph/m1X1TdUR44rZ.gif",
                "banner_image": "https://media2.giphy.com/headers/ralph/m1X1TdUR44rZ.gif",
                "profile_url": "https://giphy.com/ralph/",
                "username": "ralph",
                "display_name": "MANGOTEETH",
                "is_verified": false
            },
            "images": {
                "fixed_height_still": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/200_s.gif",
                    "width": "266",
                    "height": "200",
                    "size": "16848"
                },
                "original_still": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy_s.gif",
                    "width": "400",
                    "height": "301",
                    "size": "72088"
                },
                "fixed_width": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/200w.gif",
                    "width": "200",
                    "height": "151",
                    "size": "537106",
                    "mp4": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/200w.mp4",
                    "mp4_size": "63925",
                    "webp": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/200w.webp",
                    "webp_size": "143444"
                },
                "fixed_height_small_still": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/100_s.gif",
                    "width": "133",
                    "height": "100",
                    "size": "6135"
                },
                "fixed_height_downsampled": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/200_d.gif",
                    "width": "266",
                    "height": "200",
                    "size": "117497",
                    "webp": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/200_d.webp",
                    "webp_size": "63366"
                },
                "preview": {
                    "width": "173",
                    "height": "130",
                    "mp4": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy-preview.mp4",
                    "mp4_size": "27738"
                },
                "fixed_height_small": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/100.gif",
                    "width": "133",
                    "height": "100",
                    "size": "315806",
                    "mp4": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/100.mp4",
                    "mp4_size": "37890",
                    "webp": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/100.webp",
                    "webp_size": "91570"
                },
                "downsized_still": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy-downsized_s.gif",
                    "width": "400",
                    "height": "301",
                    "size": "25512"
                },
                "downsized": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy-downsized.gif",
                    "width": "400",
                    "height": "301",
                    "size": "1437869"
                },
                "downsized_large": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy.gif",
                    "width": "400",
                    "height": "301",
                    "size": "2917323"
                },
                "fixed_width_small_still": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/100w_s.gif",
                    "width": "100",
                    "height": "76",
                    "size": "4408"
                },
                "preview_webp": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy-preview.webp",
                    "width": "216",
                    "height": "162",
                    "size": "37612"
                },
                "fixed_width_still": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/200w_s.gif",
                    "width": "200",
                    "height": "151",
                    "size": "15558"
                },
                "fixed_width_small": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/100w.gif",
                    "width": "100",
                    "height": "76",
                    "size": "176430",
                    "mp4": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/100w.mp4",
                    "mp4_size": "25641",
                    "webp": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/100w.webp",
                    "webp_size": "51630"
                },
                "downsized_small": {
                    "width": "349",
                    "height": "262",
                    "mp4": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy-downsized-small.mp4",
                    "mp4_size": "78484"
                },
                "fixed_width_downsampled": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/200w_d.gif",
                    "width": "200",
                    "height": "151",
                    "size": "73979",
                    "webp": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/200w_d.webp",
                    "webp_size": "39700"
                },
                "downsized_medium": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy.gif",
                    "width": "400",
                    "height": "301",
                    "size": "2917323"
                },
                "original": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy.gif",
                    "width": "400",
                    "height": "301",
                    "size": "2917323",
                    "frames": "58",
                    "mp4": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy.mp4",
                    "mp4_size": "293470",
                    "webp": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy.webp",
                    "webp_size": "341412",
                    "hash": "cb07d4814f5dca5e65b48ddb5a8c886a"
                },
                "fixed_height": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/200.gif",
                    "width": "266",
                    "height": "200",
                    "size": "929846",
                    "mp4": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/200.mp4",
                    "mp4_size": "95664",
                    "webp": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/200.webp",
                    "webp_size": "254858"
                },
                "looping": {
                    "mp4": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy-loop.mp4",
                    "mp4_size": "1971852"
                },
                "original_mp4": {
                    "width": "480",
                    "height": "360",
                    "mp4": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy.mp4",
                    "mp4_size": "293470"
                },
                "preview_gif": {
                    "url": "https://media1.giphy.com/media/3rgXBrLlRs4ZlpnVDO/giphy-preview.gif",
                    "width": "134",
                    "height": "101",
                    "size": "48469"
                },
                "480w_still": {
                    "url": "https://media3.giphy.com/media/3rgXBrLlRs4ZlpnVDO/480w_s.jpg",
                    "width": "480",
                    "height": "361"
                }
            },
            "title": "huddle up go team GIF by MANGOTEETH",
            "analytics": {
                "onload": {
                    "url": "https://giphy-analytics.giphy.com/simple_analytics?response_id=5ce97a8a58744e72738879a0&event_type=GIF_SEARCH&gif_id=3rgXBrLlRs4ZlpnVDO&action_type=SEEN"
                },
                "onclick": {
                    "url": "https://giphy-analytics.giphy.com/simple_analytics?response_id=5ce97a8a58744e72738879a0&event_type=GIF_SEARCH&gif_id=3rgXBrLlRs4ZlpnVDO&action_type=CLICK"
                },
                "onsent": {
                    "url": "https://giphy-analytics.giphy.com/simple_analytics?response_id=5ce97a8a58744e72738879a0&event_type=GIF_SEARCH&gif_id=3rgXBrLlRs4ZlpnVDO&action_type=SENT"
                }
            }
        }`