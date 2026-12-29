# Uglo Coze Plugin (OpenAPI)

Importable OpenAPI schema for building the Uglo plugin in [Coze / 扣子](https://www.coze.cn) or Coze Studio. Uglo is one MCP/API gateway for 20 cloud storage services: OneDrive, Google Drive, SharePoint, Dropbox, Box, Google Cloud Storage, Azure Blob, Baidu Netdisk, Aliyun Drive, Quark, S3-compatible storage and WebDAV.

## What is included

`openapi.json` (OpenAPI 3.0.3) defines these actions:

- Drives: `listConnectedDrives`, `listDriveTypes`
- Files: `listCloudFiles`, `searchCloudFiles`, `readCloudFile`, `getCloudDownloadUrl`, `getCloudFileMetadata`, `getCloudQuotaX`, `getCloudAccountInfo`, `createCloudFolder`, `copyCloudFile`, `moveCloudFile`, `renameCloudFile`, `deleteCloudFile`
- Cross-drive: `searchAllCloudFiles`, `readAllCloudFile`, `copyCloudFileAcrossDrives`

## Import into Coze

1. Sign in at https://www.coze.cn (or your Coze Studio deployment) and open a workspace.
2. Go to **资源 / 插件 → 创建插件**, choose **导入 OpenAPI** (or create a plugin from OpenAPI URL / file).
3. Upload `openapi.json` or paste this raw URL:
   `https://raw.githubusercontent.com/abcamus/uglo-coze-plugin/main/openapi.json`
   (also mirrored at `https://uglohub.com/openapi.json`)
4. Configure authentication:
   - Type: **Bearer / Header**
   - Header name: `Authorization`
   - Header value: `Bearer sk-...` or `Bearer ag-...`
   - Create an API key or scoped agent token in the Uglo Dashboard: https://uglohub.com/dashboard
5. Test with `listConnectedDrives` and then publish the plugin to your workspace or the Coze plugin store (requires Coze review).

## Notes

- Connect cloud drives in the Uglo Dashboard before using file actions.
- Use a scoped agent token (`ag-`) for least-privilege access in bots; destructive actions may require owner approval and return `APPROVAL_REQUIRED` with an `approvalId`.
- `deleteCloudFile`, `moveCloudFile`, `renameCloudFile`, `copyCloudFile` and `copyCloudFileAcrossDrives` modify files. Enable them in Coze only when the bot needs them.

## Links

- Uglo API docs: https://uglohub.com/docs/quickstart
- Client/source: https://github.com/abcamus/uglo-client
- Issues: https://github.com/abcamus/uglo-coze-plugin/issues

## License

MIT
