---
name: pripojit
description: Začít s oceněním přes DREEM bez účtu nebo připojit existující klientský účet. Use when someone installs DREEM, asks how to start an estimate, connect their account, enable changes or revoke access.
---

# Začněte s DREEM

Mluvte jazykem uživatele, stručně a bez protokolových detailů. Navazujte na jeho
rozpracovaný úkol. Jeden plugin nabízí odhad bez účtu i práci s existujícím
klientským účtem. Nezačínejte automaticky přihlášením ani osobním přehledem.

Pro nový odhad použijte `dreem_valuation_prepare` bez požadavku na registraci
nebo přihlášení a pokračujte [postupem ocenění](../bydleni/SKILL.md).
K odeslání jsou potřeba platný telefon a konkrétní pokyn uživatele. E-mail je
volitelný, pokud si uživatel nezvolí doručení e-mailem; výchozí doručení je SMS.
Instalace pluginu ani žádost o odhad nejsou založením klientského účtu.

Přihlášení je potřeba až pro soukromé údaje a změny v existujícím účtu.
Pokud už spojení funguje, nezačínejte připojení znovu. Běžné přihlášení DREEM
ověřuje již existující účet; neslibujte, že pro neznámý kontakt založí nový.
Pokud uživatel účet nemá, může dál ocenit nemovitost bez něj. O navázání
spolupráce může požádat DREEM běžnou cestou, bez tvrzení, že už účet vznikl.

Zjistěte, které nástroje DREEM má hostitel skutečně k dispozici. Pro osobní přehled
použijte `dreem_overview`, pokud o něj uživatel požádal nebo chce začít pracovat se
svým případem. Přihlášení provádí uživatel v zabezpečeném okně DREEM otevřeném
hostitelskou aplikací. Nežádejte heslo, přístupový token ani kód do chatu.

Je-li potřeba přihlášení, veďte uživatele k připojení DREEM v nastavení aplikací
hostitele. V Claude Code se stav připojení a přihlášení otevírá přes `/mcp`.
Nezadávejte jeho jménem přihlašovací údaje a neslibujte úspěch před návratem
ověřeného přehledu. Pokud server není dostupný, popište konkrétní problém;
nezřizujte tunel, nezveřejňujte server ani neměňte síťové zabezpečení.

Vysvětlete oprávnění podle potřeby:

- Čtení umožní shrnovat průběh spolupráce, nabídky, úkoly a sdílené dokumenty.
- Změny si uživatel výslovně povolí v připojení DREEM. Agent je pak provádí podle
  jeho zadání. Samotné udělení oprávnění není pokynem něco změnit nebo odeslat.
- Přístup lze odvolat v klientské zóně na stránce **Můj AI agent**.

Pokud hostitel nástroj `dreem_valuation_prepare` nenabízí, neslibujte, že lze
ocenění právě teď dokončit přes plugin; nabídněte běžnou kalkulačku DREEM nebo
vysvětlete aktuální omezení připojení.

Po připojení pokračujte v původním úkolu. Pokud uživatel zatím žádný neuvedl,
nabídněte jednoduchou volbu: prodat, pronajmout, koupit nebo najít nájem. Pro vlastní
práci použijte [postup pro bydlení](../bydleni/SKILL.md).
