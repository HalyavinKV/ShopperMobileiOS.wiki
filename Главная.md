Welcome to the ShopperMobileiOS wiki!

# Firebase
Для подключения требуется файл google-services.json
```json
{
  "project_info": {
    "project_number": "202116689112",
    "firebase_url": "https://shopper-172f6.firebaseio.com",
    "project_id": "shopper-172f6",
    "storage_bucket": "shopper-172f6.appspot.com"
  },
  "client": [
    {
      "client_info": {
        "mobilesdk_app_id": "1:202116689112:android:1b01e7b999307696",
        "android_client_info": {
          "package_name": "ru.businessculture.shopper"
        }
      },
      "oauth_client": [
        {
          "client_id": "202116689112-beipeg08mld8pflul5n5iebr91htjbni.apps.googleusercontent.com",
          "client_type": 3
        }
      ],
      "api_key": [
        {
          "current_key": "AIzaSyAyAad0O0_gKiGXfkw2VbvWcy3BXCY5wWU"
        }
      ],
      "services": {
        "analytics_service": {
          "status": 1
        },
        "appinvite_service": {
          "status": 1,
          "other_platform_oauth_client": []
        },
        "ads_service": {
          "status": 2
        }
      }
    }
  ],
  "configuration_version": "1"
}
```
## [Notifications](https://firebase.google.com/docs/notifications/)
Используется для взаимодействия мобильного приложения и РММ

## [Remote config](https://firebase.google.com/docs/remote-config/)
Используется для удаленного управления значениями настроек.
Настройки:
* **card_motivator_show_period_day** = 7, период показа мотиватора подключения карты, измеряется в днях;
* **profile_motivator_show_period_day** = 7, период показа мотиватора заполнения профиля, измеряется в днях



