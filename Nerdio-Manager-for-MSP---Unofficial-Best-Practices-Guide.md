Welcome to the Nerdio Manager for MSP - Un-official Best Practices Guide. I will take you through step by step through setting up an AVD environment using Nerdio Manager for MSP and at each step, I will show you all the options to consider.

## Getting Started: Initial Setup After Install

### Whitelabel Nerdio Manager

Select your company colors and upload your logo, change your application name.
![image](https://github.com/tonycaidotcom/nmm/assets/66525049/94249bef-e2b2-43b9-9df0-86898bf6c345)

### Add Global FSLogix Profiles Storage

![image](https://github.com/tonycaidotcom/nmm/assets/66525049/66879905-f407-4ee9-9c2b-c8769ceca451)

### Global FSLogix Profiles

These are the options I use for a problem free FSLogix configuration (VM DC and AADDS Only)

> "DeleteLocalProfileWhenVHDShouldApply"=dword:1

> "PreventLoginWithFailure"=dword:1

> "PreventLoginWithTempProfile"=dword:1

> "VolumeType"=string:"vhdx"

> "FlipFlopProfileDirectoryName"=dword:1

> "SizeinMBs"=dword:30000

> "IsDynamic"=dword:1


![image](https://github.com/tonycaidotcom/nmm/assets/66525049/5a467881-8b89-4c15-852e-ca2ae917dd6e)


These options are for Azure AD Join and using Azure Files Premium

> "DeleteLocalProfileWhenVHDShouldApply"=dword:1

> "PreventLoginWithFailure"=dword:1

> "PreventLoginWithTempProfile"=dword:1

> "VolumeType"=string:"vhdx"

> "FlipFlopProfileDirectoryName"=dword:1

> **"AccessNetworkAsComputerObject"=dword:1**

> "SizeinMBs"=dword:30000

> "IsDynamic"=dword:1


![image](https://github.com/tonycaidotcom/nmm/assets/66525049/78f24254-6901-454c-a844-36820fb88fd0)


### Redirections

Excludes Microsoft Teams cache from roaming with FSLogix reduces profile bloat and improves performance.

`<?xml version="1.0" encoding="UTF-8"?><FrxProfileFolderRedirection>`
`<Excludes>`
`<Exclude Copy="0">AppData\Local\SquirrelTemp</Exclude>`
`<Exclude Copy="0">AppData\Local\Microsoft\Teams\Current\Locales</Exclude>`
`<Exclude Copy="0">AppData\Local\Microsoft\Teams\Packages\SquirrelTemp</Exclude>`
`<Exclude Copy="0">AppData\Local\Microsoft\Teams\current\resources\locales</Exclude>`
`<Exclude Copy="0">AppData\Local\Microsoft\Teams\Current\Locales</Exclude>`
`<Exclude Copy="0">AppData\Roaming\Microsoft\Teams\Service Worker\CacheStorage</Exclude>`
`<Exclude Copy="0">AppData\Roaming\Microsoft\Teams\Application Cache</Exclude>`
`<Exclude Copy="0">AppData\Roaming\Microsoft\Teams\Cache</Exclude>`
`<Exclude Copy="0">AppData\Roaming\Microsoft Teams\Logs</Exclude>`
`<Exclude Copy="0">AppData\Roaming\Microsoft\Teams\media-stack</Exclude>`
`</Excludes>`
`</FrxProfileFolderRedirection>`

### Adding Global Views

Global Views are a great way to see status of things across multiple customers in a single dashboard. For example, you can create a view that looks only at failed backups across all your customers or have another view that looks at non-compliant Intune devices.

![image](https://github.com/tonycaidotcom/nmm/assets/66525049/e4ffc514-d96f-451e-9428-2223a371c050)

### Enabling Notifications

Notifications allows the MSP to create conditions for when if met, an email can get sent out to a support email address to automatically open a ticket.

![image](https://github.com/tonycaidotcom/nmm/assets/66525049/bc9747a6-d4f0-4caa-87b5-b27fc92e658d)
