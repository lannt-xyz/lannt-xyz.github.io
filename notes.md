```text
function Get-SelfTestText {
    $hex = { param($b) (($b | ForEach-Object { $_.ToString('x2') }) -join '') }
    $rfcKey = ConvertFrom-Base32 'GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ'
    $rfc = Get-Totp $rfcKey 59
    $dummy = ConvertFrom-Base32 'JBSWY3DPEHPK3PXP'
    $unix = [DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
    $d = Get-Totp $dummy $unix
    $verdict = if ($rfc.Code -eq '287082') { 'DUNG' } else { 'SAI' }
    return ("1) RFC 6238 (mong doi 287082): ra $($rfc.Code) -> $verdict`n" +
            "   key bytes: $(& $hex $rfcKey)`n" +
            "   (dung phai la 3132333435363738393031323334353637383930)`n`n" +
            "2) Secret thu JBSWY3DPEHPK3PXP`n" +
            "   key bytes: $(& $hex $dummy)`n" +
            "   (dung phai la 48656c6c6f21deadbeef)`n" +
            "   Ma bay gio: $($d.Code)  (con $($d.Left) giay)`n" +
            "   Gio UTC: $([DateTimeOffset]::UtcNow.ToString('yyyy-MM-dd HH:mm:ss'))`n`n" +
            "3) Secret dang dung: $(($State.key).Length) byte, 4 byte dau: $(& $hex ($State.key[0..3]))")
}
```

```
$null = $menu.Items.Add('Kiem tra thuat toan', $null, { [void][System.Windows.Forms.MessageBox]::Show((Get-SelfTestText), 'Kiem tra OTP Widget') })
```
