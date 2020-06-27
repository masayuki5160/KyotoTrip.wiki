Welcome to the KyotoTrip wiki!

## Note

### Update App Store Connect session with fastlane

1. Get session using the command below.

```
fastlane spaceauth -u [Id for app store connect]
```

2. Update **FASTLANE_SESSION** in GitHub secrets.

## Appendix
- [GitHub ActionsからFastlaneを使ってApp Store ConnectへIPAをアップロードする](https://qiita.com/masayuki5160/items/def7492c920c0f5a0e46)
  - CICD環境構築時のメモをまとめています