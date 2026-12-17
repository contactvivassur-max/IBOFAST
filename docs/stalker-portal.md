# Stalker Portal — MAG model and User-Agent

Some servers reject the Stalker connection for two reasons:
1. They require a known **MAG model** (MAG254, MAG322…) in the `X-User-Agent` header and in `stb_type`.
2. They accept only certain **User-Agent** strings (MAG200 stbapp, VLC…).

Screen: `mockups/add-playlist-stalker-gold.html` (+ `.png`).

## 1. New form fields

| Field | Values | Default |
|---|---|---|
| MAG model | MAG200, MAG245, MAG250, MAG254, MAG256, MAG322, MAG324, MAG349, MAG351, MAG352, MAG420, MAG424, MAG520, MAG524 | MAG254 |
| User-Agent | see the table below + free text | MAG200 stbapp |

| Label | User-Agent string |
|---|---|
| MAG200 stbapp (default) | `Mozilla/5.0 (QtEmbedded; U; Linux; C) AppleWebKit/533.3 (KHTML, like Gecko) MAG200 stbapp ver: 2 rev: 250 Safari/533.3` |
| VLC 3.0.18 | `VLC/3.0.18 LibVLC/3.0.18` |
| Custom | free text entered by the user |

Save both values with the playlist (`stbModel`, `userAgent`).

## 2. Headers sent with every portal request

```
User-Agent:    <userAgent you chose>
X-User-Agent:  Model: <stbModel>; Link: Ethernet
Referer:       <portal>/c/
Cookie:        mac=<MAC url-encoded>; stb_lang=en; timezone=Europe/Paris
Authorization: Bearer <token>        (after the handshake)
Accept:        */*
```

The **same User-Agent** must also be sent to the player (ExoPlayer/VLC) when it plays the `cmd` links, otherwise some servers return 403.

## 3. Connection sequence

```
GET <api>?type=stb&action=handshake&token=&JsHttpRequest=1-xml
    -> js.token
GET <api>?type=stb&action=get_profile&hd=1&stb_type=<stbModel>
        &sn=<SN>&device_id=&device_id2=&signature=
        &ver=ImageDescription: 0.2.18-r23-250; ImageDate: Fri Jan 15 15:20:44 EET 2016; PORTAL version: 5.6.1; API Version: JS API version: 343; STB API version: 146; Player Engine version: 0x58c
        &image_version=218&hw_version=1.7-BD-00&num_banks=2&auth_second_step=1&not_valid_token=0
        &JsHttpRequest=1-xml
```

`<api>` is derived from the URL the user entered (try them in order until one returns a token):
1. `<base>/portal.php`
2. `<base>/server/load.php`
3. `<base>/stalker_portal/server/load.php`

(`<base>` = the URL with any trailing `/c` or `/c/` removed.)

## 4. Automatic fallback (recommended)

If the handshake fails (HTTP 403/401, empty `token`, or invalid JSON), try again automatically in this order and save the combination that works:

1. The model and User-Agent the user chose
2. MAG254 + MAG200 stbapp
3. MAG322 + MAG200 stbapp
4. MAG254 + `VLC/3.0.18 LibVLC/3.0.18`

## 5. Example (Kotlin / OkHttp)

```kotlin
val UA_MAG200 = "Mozilla/5.0 (QtEmbedded; U; Linux; C) AppleWebKit/533.3 (KHTML, like Gecko) MAG200 stbapp ver: 2 rev: 250 Safari/533.3"
val UA_VLC = "VLC/3.0.18 LibVLC/3.0.18"

fun Request.Builder.stalkerHeaders(p: StalkerPlaylist, token: String?) = apply {
    header("User-Agent", p.userAgent ?: UA_MAG200)
    header("X-User-Agent", "Model: ${p.stbModel ?: "MAG254"}; Link: Ethernet")
    header("Referer", p.base.trimEnd('/') + "/c/")
    header("Cookie", "mac=${URLEncoder.encode(p.mac.uppercase(), "UTF-8")}; stb_lang=en; timezone=Europe/Paris")
    header("Accept", "*/*")
    token?.let { header("Authorization", "Bearer $it") }
}
```
