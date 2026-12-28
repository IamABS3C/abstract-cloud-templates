# Abstract cloud templates (moved)

The Azure and Microsoft Sentinel templates and guides moved to
[IamABS3C/absec-destinations](https://github.com/IamABS3C/absec-destinations), with its site at
https://iamabs3c.github.io/absec-destinations/.

This repository is archived and no longer updated. Its AWS and Google Cloud templates stay here for reference only and are
not maintained.

## Where things are now

| Here | Now |
|---|---|
| `templates/azure/<template-id>` | [`destinations/microsoft-sentinel/templates/<template-id>`](https://github.com/IamABS3C/absec-destinations/tree/main/destinations/microsoft-sentinel/templates) |
| `templates/azure/azure-destination-event-hub` | [`destinations/azure-event-hubs/templates/azure-destination-event-hub`](https://github.com/IamABS3C/absec-destinations/tree/main/destinations/azure-event-hubs/templates/azure-destination-event-hub) |
| `docs/azure/GUIDE.md` (Azure setup guide) | [`destinations/microsoft-sentinel/guides/azure/GUIDE.md`](https://github.com/IamABS3C/absec-destinations/blob/main/destinations/microsoft-sentinel/guides/azure/GUIDE.md) |
| Sentinel setup walkthrough | https://iamabs3c.github.io/absec-destinations/sentinel-walkthrough/ |

Every Deploy to Azure button in absec-destinations reads its template from that repository's `main` branch.
