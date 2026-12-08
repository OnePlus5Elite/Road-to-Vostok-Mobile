{
  "dns": {
    "hosts": {
      "common.dot.dns.yandex.net": [
        "77.88.8.8",
        "77.88.8.1"
      ]
    },
    "servers": [
      {
        "address": "https://common.dot.dns.yandex.net/dns-query",
        "domains": [
          "domain:ru",
          "domain:su",
          "domain:by",
          "domain:xn--p1ai",
          "domain:yandex.net",
          "domain:yndx.net",
          "domain:yastatic.net",
          "domain:yandex.plus",
          "domain:ya.ru",
          "domain:vk.com",
          "domain:vk.ru",
          "domain:vk.me",
          "domain:vk.cc",
          "domain:vk.video",
          "domain:vk.music",
          "domain:vk-cdn.net",
          "domain:vkuser.net",
          "domain:vkuseraudio.net",
          "domain:vkuserphoto.ru",
          "domain:vkuservideo.net",
          "domain:userapi.com",
          "domain:vk-apps.com",
          "domain:ok.ru",
          "domain:okcdn.ru",
          "domain:mail.ru",
          "domain:my.com",
          "domain:my.games",
          "domain:imgsmail.ru",
          "domain:ozon.st",
          "domain:ozonusercontent.com",
          "domain:avito.st",
          "domain:wbstatic.net",
          "domain:wbbasket.ru",
          "domain:lenta.com",
          "domain:okko.tv",
          "domain:sberzvuk.com",
          "domain:alfabank.com",
          "domain:alfabank.st",
          "domain:alfabank.biz",
          "domain:vtb.com",
          "domain:vtb.digital",
          "domain:vtb.in",
          "domain:vtb.site",
          "domain:kaspersky.com",
          "domain:drweb.com",
          "domain:rt.com",
          "domain:app-global.adspower.net"
        ],
        "skipFallback": true
      },
      {
        "address": "https://1.1.1.1/dns-query"
      },
      {
        "address": "https://8.8.8.8/dns-query"
      },
      "1.1.1.1"
    ],
    "queryStrategy": "UseIPv4"
  },
  "log": {
    "loglevel": "warning"
  },
  "policy": {
    "levels": {
      "0": {
        "connIdle": 180,
        "handshake": 6,
        "bufferSize": 2,
        "uplinkOnly": 8,
        "downlinkOnly": 8,
        "statsUserUplink": false,
        "statsUserDownlink": false
      }
    },
    "system": {
      "statsInboundUplink": false,
      "statsOutboundUplink": false,
      "statsInboundDownlink": false,
      "statsOutboundDownlink": false
    }
  },
  "routing": {
    "rules": [
      {
        "type": "field",
        "protocol": [
          "bittorrent"
        ],
        "outboundTag": "block"
      },
      {
        "ip": [
          "geoip:private"
        ],
        "type": "field",
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "domain": [
          "domain:localhost"
        ],
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "domain": [
          "regexp:.*\\.su$",
          "regexp:.*\\.by$",
          "regexp:.*\\.xn--p1ai$",
          "regexp:^(.+\\.)?mail\\.ru$",
          "regexp:^(.+\\.)?yandex\\.(aero|az|by|cloud|co\\.il|com(\\.am|\\.ge|\\.ru|\\.tr|\\.ua)?|de|ee|eu|fi|fr|jobs|kg|kz|lt|lv|md|net|org|pl|ru|st|sx|tj|tm|tr|ua|uz)$",
          "regexp:^(.+\\.)?(vk\\.(com|ru|me|cc|video|music)|vk-cdn\\.net|vkuser\\.net|vkuseraudio\\.net|vkuserphoto\\.ru|vkuservideo\\.net|vk-apps\\.com|vk-portal\\.net|cdn-vk\\.ru)$",
          "regexp:^(.+\\.)?ok(cdn)?\\.ru$",
          "regexp:^(.+\\.)?2gis\\.(ae|am|az|by|com(\\.cy)?|cz|ge|kg|kz|ru|tj|ua|uz)$",
          "regexp:^(.+\\.)?vtb\\.ru$",
          "regexp:^(.+\\.)?rzd\\.ru$",
          "regexp:^(.+\\.)?gosuslugi\\.ru$",
          "regexp:^(.+\\.)?ozon(e)?\\.ru$",
          "regexp:^(.+\\.)?wb\\.ru$",
          "regexp:^(.+\\.)?wildberries\\.ru$",
          "regexp:^(.+\\.)?kinopoisk\\.ru$",
          "regexp:^(.+\\.)?alfa.*\\.ru$",
          "regexp:^(.+\\.)?t(2|ele2)\\.ru$",
          "regexp:^(.+\\.)?lemanapro\\.ru$",
          "regexp:^(.+\\.)?rutube\\.ru$",
          "regexp:^(.+\\.)?mts.*\\.ru$",
          "regexp:^(.+\\.)?dzen.*\\.ru$",
          "regexp:^(.+\\.)?x5.*\\.ru$",
          "regexp:^(.+\\.)?beeline\\.ru$",
          "regexp:^(.+\\.)?megafon\\.ru$",
          "regexp:^alfa(-?[a-z]+)?\\.(ru|com|biz|st)$",
          "regexp:^api\\.(a\\.mts|avito|expf|max|mindbox)\\.ru$",
          "regexp:^vtb(-?[a-z0-9]+)?\\.(ru|com|in|digital|site|bank\\.in|fut\\.ru|corp\\.ru|promo)$",
          "regexp:^[0-9]+\\.mc\\.yandex\\.ru$",
          "regexp:^[0-9]{2}\\.img\\.avito\\.st$",
          "regexp:^sun[0-9]+(-[0-9]+)?\\.userapi\\.com$",
          "regexp:^sso-app[0-9]+\\.vtb\\.ru$",
          "domain:yastatic.net",
          "domain:yandex.plus",
          "domain:ya.ru",
          "domain:yndx.net",
          "domain:mail.ru",
          "domain:vk.com",
          "domain:vk.ru",
          "domain:vk.me",
          "domain:vk.cc",
          "domain:vk-cdn.net",
          "domain:vkuser.net",
          "domain:vkuseraudio.net",
          "domain:vkuservideo.net",
          "domain:userapi.com",
          "domain:vk-apps.com",
          "domain:vk.video",
          "domain:vk.music",
          "domain:ok.ru",
          "domain:okcdn.ru",
          "domain:my.com",
          "domain:my.games",
          "domain:imgsmail.ru",
          "domain:gov.ru",
          "domain:government.ru",
          "domain:kremlin.ru",
          "domain:gosuslugi.ru",
          "domain:gu-st.ru",
          "domain:cikrf.ru",
          "domain:izbirkom.ru",
          "domain:nalog.ru",
          "domain:nalog.gov.ru",
          "domain:mos.ru",
          "domain:mosreg.ru",
          "domain:volgograd.ru",
          "domain:47news.ru",
          "domain:nspk.ru",
          "domain:bilet.nspk.ru",
          "domain:mironline.ru",
          "domain:sber.ru",
          "domain:sberbank.ru",
          "domain:domclick.ru",
          "domain:tbank.ru",
          "domain:tinkoff.ru",
          "domain:alfabank.ru",
          "domain:alfabank.com",
          "domain:alfabank.st",
          "domain:alfabank.biz",
          "domain:vtb.ru",
          "domain:vtb.com",
          "domain:vtb.digital",
          "domain:vtb.in",
          "domain:vtb.site",
          "domain:vtb.bank.in",
          "domain:vtb.promo",
          "domain:vtb.fut.ru",
          "domain:vtb.corp.ru",
          "domain:gazprombank.ru",
          "domain:rshb.ru",
          "domain:psbank.ru",
          "domain:sovcombank.ru",
          "domain:raiffeisen.ru",
          "domain:rosbank.ru",
          "domain:mkb.ru",
          "domain:uralsib.ru",
          "domain:yoomoney.ru",
          "domain:finuslugi.ru",
          "domain:mts.ru",
          "domain:mtsbank.ru",
          "domain:mts-link.ru",
          "domain:beeline.ru",
          "domain:megafon.ru",
          "domain:t2.ru",
          "domain:tele2.ru",
          "domain:yota.ru",
          "domain:rt.ru",
          "domain:rostelecom.ru",
          "domain:ozon.ru",
          "domain:ozon.st",
          "domain:ozonusercontent.com",
          "domain:wildberries.ru",
          "domain:wb.ru",
          "domain:wbstatic.net",
          "domain:wbbasket.ru",
          "domain:avito.ru",
          "domain:avito.st",
          "domain:auto.ru",
          "domain:megamarket.ru",
          "domain:lamoda.ru",
          "domain:lemanapro.ru",
          "domain:leroymerlin.ru",
          "domain:lmru.tech",
          "domain:dns-shop.ru",
          "domain:mvideo.ru",
          "domain:eldorado.ru",
          "domain:citilink.ru",
          "domain:x5.ru",
          "domain:x5club.ru",
          "domain:pyaterochka.ru",
          "domain:perekrestok.ru",
          "domain:magnit.ru",
          "domain:lenta.com",
          "domain:lenta.ru",
          "domain:vkusvill.ru",
          "domain:kuper.ru",
          "domain:samokat.ru",
          "domain:cian.ru",
          "domain:hh.ru",
          "domain:superjob.ru",
          "domain:pochta.ru",
          "domain:russianpost.ru",
          "domain:cdek.ru",
          "domain:kinopoisk.ru",
          "domain:dzen.ru",
          "domain:rutube.ru",
          "domain:rutube.sport",
          "domain:rutube.video",
          "domain:rutubelist.ru",
          "domain:okko.tv",
          "domain:ivi.ru",
          "domain:wink.ru",
          "domain:start.ru",
          "domain:premier.one",
          "domain:more.tv",
          "domain:smotrim.ru",
          "domain:sberzvuk.com",
          "domain:rzd.ru",
          "domain:aeroflot.ru",
          "domain:s7.ru",
          "domain:pobeda.aero",
          "domain:tutu.ru",
          "domain:taximaxim.ru",
          "domain:kaspersky.com",
          "domain:drweb.com",
          "domain:kommersant.ru",
          "domain:rt.com",
          "domain:gazeta.ru",
          "domain:kp.ru",
          "domain:rbc.ru",
          "domain:rambler.ru",
          "domain:gismeteo.com",
          "domain:mindbox.ru",
          "domain:max.ru",
          "domain:oneme.ru",
          "domain:mradx.net",
          "domain:auth-nsdi.ru",
          "domain:res-nsdi.ru",
          "domain:moysklad.ru",
          "domain:app-global.adspower.net",
          "domain:expf.ru"
        ],
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "network": "tcp,udp",
        "inboundTag": [
          "socks",
          "http"
        ],
        "balancerTag": "Auto_Balancer"
      }
    ],
    "balancers": [
      {
        "tag": "Auto_Balancer",
        "selector": [
          "t1"
        ],
        "strategy": {
          "type": "leastLoad",
          "settings": {
            "costs": [
              {
                "match": "^t1($|-)",
                "value": 100,
                "regexp": true
              }
            ],
            "maxRTT": "2s",
            "expected": 1,
            "baselines": [
              "300ms",
              "600ms",
              "1s"
            ]
          }
        }
      }
    ],
    "domainMatcher": "hybrid",
    "domainStrategy": "IPIfNonMatch"
  },
  "inbounds": [
    {
      "tag": "socks",
      "port": 10808,
      "listen": "127.0.0.1",
      "protocol": "socks",
      "settings": {
        "udp": true,
        "auth": "noauth"
      },
      "sniffing": {
        "enabled": true,
        "routeOnly": false,
        "destOverride": [
          "http",
          "tls",
          "quic"
        ]
      }
    },
    {
      "tag": "http",
      "port": 10809,
      "listen": "127.0.0.1",
      "protocol": "http",
      "settings": {
        "allowTransparent": false
      },
      "sniffing": {
        "enabled": true,
        "routeOnly": false,
        "destOverride": [
          "http",
          "tls",
          "quic"
        ]
      }
    }
  ],
  "outbounds": [
    {
      "tag": "t1",
      "protocol": "hysteria",
      "settings": {
        "address": "brfi2.catneuro.su",
        "port": 9443,
        "version": 2
      },
      "streamSettings": {
        "network": "hysteria",
        "hysteriaSettings": {
          "version": 2,
          "auth": "643838a1-af7a-43cc-be0e-508317eb9cba"
        },
        "security": "tls",
        "tlsSettings": {
          "serverName": "brfi2.catneuro.su",
          "fingerprint": "firefox",
          "alpn": [
            "h3"
          ]
        },
        "finalmask": {
          "quicParams": {
            "bbrProfile": "standard",
            "congestion": "bbr",
            "maxIncomingStreams": 8192,
            "maxStreamReceiveWindow": 33554432,
            "initStreamReceiveWindow": 4194304,
            "maxConnectionReceiveWindow": 67108864,
            "initConnectionReceiveWindow": 16777216
          }
        }
      }
    },
    {
      "tag": "t1-2",
      "protocol": "hysteria",
      "settings": {
        "address": "br4.catneuro.su",
        "port": 9443,
        "version": 2
      },
      "streamSettings": {
        "network": "hysteria",
        "hysteriaSettings": {
          "version": 2,
          "auth": "643838a1-af7a-43cc-be0e-508317eb9cba"
        },
        "security": "tls",
        "tlsSettings": {
          "serverName": "br4.catneuro.su",
          "fingerprint": "firefox",
          "alpn": [
            "h3"
          ]
        },
        "finalmask": {
          "quicParams": {
            "bbrProfile": "standard",
            "congestion": "bbr",
            "maxIncomingStreams": 8192,
            "maxStreamReceiveWindow": 33554432,
            "initStreamReceiveWindow": 4194304,
            "maxConnectionReceiveWindow": 67108864,
            "initConnectionReceiveWindow": 16777216
          }
        }
      }
    },
    {
      "tag": "direct",
      "protocol": "freedom"
    },
    {
      "tag": "block",
      "protocol": "blackhole",
      "settings": {
        "response": {
          "type": "none"
        }
      }
    }
  ],
  "burstObservatory": {
    "pingConfig": {
      "timeout": "2s",
      "interval": "60s",
      "sampling": 3,
      "httpMethod": "GET",
      "destination": "https://gstatic.com/generate_204"
    },
    "subjectSelector": [
      "t1"
    ]
  },
  "remarks": "🇫🇷 Франция [Wi-Fi]"
}
