[Repeater/SimplexLogic]
TX_CTCSS=SQL_OPEN
TX_CTCSS=ALWAYS

[Tx1]
CTCSS_FQ=136.5
CTCSS_LEVEL=20

vim /usr/local/etc/svxlink/do0se_repeater.conf
svxlink --config /usr/local/etc/svxlink/do0se.conf --runasuser=svxlink
