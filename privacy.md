# Privacy Policy — Homelab Forgejo Backup

Last updated: December 22, 2026

## Purpose

Homelab Forgejo Backup is a personal application used exclusively by its owner to automate encrypted backups of a self-hosted Forgejo instance.

## Google Account Data

The application uses rclone to access Google Drive through the Google Drive API, requesting the `drive.file` permission.

This permission is used to create and manage files associated with the application.

## Data Storage and Security

Backup archives are encrypted locally using Restic before being uploaded to Google Drive.

The Restic encryption password is stored locally on the owner's private server. OAuth credentials are also stored locally with restricted filesystem permissions.

Google Drive stores the encrypted backup repository.

## Data Sharing

The application does not sell, distribute, or share personal Google data with third parties. Google Drive is used solely as the remote storage provider.

## Data Retention

Backup retention is managed automatically through Restic, with daily, weekly, and monthly retention policies.

## Contact

For questions about this application, contact the application owner through the support email listed on its Google OAuth consent screen.
