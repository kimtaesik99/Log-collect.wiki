$Import =Get-Content "c:\LOG\hostlist.csv"
$after = (Get-date).date
$before = (Get-date).date.addmonths(-1)
$today = (get-date).ToString("yyyyMMdd")


Foreach ($winsrv in $Import)
{
Get-EventLog -LogName application -After $after -Before $before -ComputerName $winsrv | format-table -Wrap > C:\LOG\LOGS\$winsrv\$winsrv"_"$today.log
}

