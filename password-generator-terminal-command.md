```
# Password Generator

```powershell
$bytes1 = New-Object byte[] 32
$bytes2 = New-Object byte[] 32

$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes1)
$rng.GetBytes($bytes2)
$rng.Dispose()

$MYSQL_PASSWORD = -join ($bytes1 | ForEach-Object { $_.ToString("x2") })
$MYSQL_ROOT_PASSWORD = -join ($bytes2 | ForEach-Object { $_.ToString("x2") })

Write-Host "MYSQL_PASSWORD: $MYSQL_PASSWORD"
Write-Host "MYSQL_ROOT_PASSWORD: $MYSQL_ROOT_PASSWORD" 
```
```