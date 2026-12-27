import sys
import urllib.parse
import urllib.request
import ssl
import time
import os
import webbrowser
import xbmc
import xbmcgui
import xbmcplugin
import xbmcaddon

addon = xbmcaddon.Addon()
addon_path = addon.getAddonInfo('path')
default_icon = os.path.join(addon_path, 'icon.png')
default_fanart = os.path.join(addon_path, 'fanart.jpg')

base_url = sys.argv[0]
addon_handle = int(sys.argv[1])
args = urllib.parse.parse_qs(sys.argv[2][1:])

GITHUB_RAW_BASE = "https://githubusercontent.com"
STATIONS_URL = GITHUB_RAW_BASE + "stations.txt"

# قائمة الألوان التلقائية لأسماء الإذاعات (يمكنك حذف الألوان وترك لون واحد فقط مثل ["gold"])
STATION_COLORS = [
    "gold",
    "cyan",
    "FF00E676",
    "FFFFB74D",
    "FF80DEEA",
    "FFFF8A80"
]

FALLBACK_STATIONS = [
    ("On Sport FM", "on_sport_fm.png", "on_sport_fm_fanart.jpg", "إذاعة رياضية مصرية متخصصة في نقل المباريات والبرامج التحليلية", "https://streamerr.co"),
    ("Nogoum FM 100.6", "nogoum_fm.png", "nogoum_fm_fanart.jpg", "أول إذاعة موسيقية خاصة في مصر لأحدث الأغاني العربية على تردد 100.6 FM", "https://nogoumfm.net"),
]

def resolve_image_url(img_str, fallback_img):
    img_str = img_str.strip()
    if not img_str:
        return fallback_img
    if img_str.startswith("http://") or img_str.startswith("https://"):
        return img_str
    return GITHUB_RAW_BASE + img_str

def is_web_page(url):
    clean_url = url.split('|')[0].strip().lower()
    if clean_url.endswith(('.mp3', '.aac', '.ogg', '.m3u8', '.m3u', '.pls', '.flac', '.wav', ';')):
        return False
    web_domains = ('maspero.eg/', 'nogoumfm.net/', 'https://dailymotion.com')
    return any(domain in clean_url for domain in web_domains)

def open_in_browser(url):
    if xbmc.getCondVisibility('System.Platform.Android'):
        xbmc.executebuiltin(f'StartAndroidActivity("","android.intent.action.VIEW","","{url}")')
    else:
        webbrowser.open(url)

def fetch_stations():
    stations = []
    try:
        ctx = ssl._create_unverified_context()
        url = f"{STATIONS_URL}?t={int(time.time())}"
        req = urllib.request.Request(url, headers={'User-Agent': 'Mozilla/5.0'})
        with urllib.request.urlopen(req, context=ctx, timeout=8) as response:
            content = response.read().decode('utf-8')
            for line in content.splitlines():
                line = line.strip()
                if not line or line.startswith('#'):
                    continue
                parts = [p.strip() for p in line.split('|')]
                if len(parts) >= 5:
                    name, logo, fanart, desc, stream_url = parts[0], parts[1], parts[2], parts[3], parts[4]
                    logo_url = resolve_image_url(logo, default_icon)
                    fanart_url = resolve_image_url(fanart, logo_url)
                    stations.append((name, logo_url, fanart_url, desc, stream_url))
                elif len(parts) == 4:
                    name, logo, fanart, stream_url = parts[0], parts[1], parts[2], parts[3]
                    logo_url = resolve_image_url(logo, default_icon)
                    fanart_url = resolve_image_url(fanart, logo_url)
                    stations.append((name, logo_url, fanart_url, "بث إذاعي مباشر", stream_url))
                elif len(parts) == 3:
                    name, logo, stream_url = parts[0], parts[1], parts[2]
                    logo_url = resolve_image_url(logo, default_icon)
                    stations.append((name, logo_url, logo_url, "بث إذاعي مباشر", stream_url))
    except Exception:
        pass

    if not stations:
        for name, logo, fanart, desc, stream_url in FALLBACK_STATIONS:
            logo_url = resolve_image_url(logo, default_icon)
            fanart_url = resolve_image_url(fanart, logo_url)
            stations.append((name, logo_url, fanart_url, desc, stream_url))
    return stations

def build_url(query):
    return base_url + '?' + urllib.parse.urlencode(query)

def list_stations():
    xbmcplugin.setContent(addon_handle, 'songs')
    stations = fetch_stations()
    for idx, (name, logo_url, fanart_url, desc, stream_url) in enumerate(stations):
        color = STATION_COLORS[idx % len(STATION_COLORS)]
        colored_name = f"[COLOR {color}]{name}[/COLOR]" if not name.startswith("[COLOR") else name

        li = xbmcgui.ListItem(label=colored_name)
        li.setArt({
            'thumb': logo_url,
            'icon': logo_url,
            'poster': logo_url,
            'fanart': fanart_url
        })
        li.setProperty('IsPlayable', 'true')
        info_tag = li.getMusicInfoTag()
        info_tag.setTitle(colored_name)
        info_tag.setArtist(desc)
        info_tag.setAlbum(desc)
        info_tag.setComment(desc)
        url = build_url({
            'mode': 'play',
            'url': stream_url,
            'title': colored_name,
            'desc': desc,
            'logo': logo_url,
            'fanart': fanart_url
        })
        xbmcplugin.addDirectoryItem(handle=addon_handle, url=url, listitem=li, isFolder=False)
    xbmcplugin.endOfDirectory(addon_handle)

def play_station(stream_url, title, desc, logo_url, fanart_url):
    if is_web_page(stream_url):
        open_in_browser(stream_url)
        xbmcplugin.setResolvedUrl(addon_handle, False, listitem=xbmcgui.ListItem())
        return

    play_item = xbmcgui.ListItem(path=stream_url)
    if '.m3u8' in stream_url.lower():
        play_item.setProperty('inputstream', 'inputstream.adaptive')
        play_item.setProperty('inputstream.adaptive.manifest_type', 'hls')
        play_item.setMimeType('application/vnd.apple.mpegurl')
        play_item.setContentLookup(False)

    play_item.setArt({
        'thumb': logo_url,
        'icon': logo_url,
        'poster': logo_url,
        'fanart': fanart_url
    })
    info_tag = play_item.getMusicInfoTag()
    info_tag.setTitle(title)
    info_tag.setArtist(desc)
    info_tag.setAlbum(desc)
    info_tag.setComment(desc)
    xbmcplugin.setResolvedUrl(addon_handle, True, listitem=play_item)

mode = args.get('mode', [None])[0]
if mode is None:
    list_stations()
elif mode == 'play':
    stream_url = args.get('url', [''])[0]
    title = args.get('title', ['Live Radio'])[0]
    desc = args.get('desc', ['بث إذاعي مباشر'])[0]
    logo_url = args.get('logo', [default_icon])[0]
    fanart_url = args.get('fanart', [logo_url])[0]
    play_station(stream_url, title, desc, logo_url, fanart_url)
