> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pg_wait_sampling` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pg_wait_sampling/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pg_wait_sampling on Windows

This pgextwin pilot tests upstream pg_wait_sampling v1.1.11 at commit
`7e3a5fc937393596c0a51c5881dd63d7208408d1` on PostgreSQL 15–18 for Windows x64.
The PR workflow builds with MSVC against the standard PostgreSQL Windows
installation. Upstream documents missing PostgreSQL exports as a Windows
build limitation.

The smoke test starts a disposable PostgreSQL server with
`shared_preload_libraries=pg_wait_sampling`, runs `CREATE EXTENSION pg_wait_sampling`,
and queries the current waits, history, and profile. The extension SQL
version is 1.1.

The upstream PostgreSQL License is included in [LICENSE](LICENSE).
