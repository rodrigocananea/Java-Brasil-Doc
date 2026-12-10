# NF-e com DANFE Simplificado Tipo 2 <Badge type="tip" text="v4.3.3" />

O Ajuste SINIEF 13/2026 criou o **DANFE Simplificado Tipo 2**: a NF-e (modelo 55) de venda a consumidor final impressa como cupom, em bobina, no lugar do DANFE A4. Na nota, isso é o `ide/tpImp = 6`.

- **NT 2026.002** (v1.11): regras de validação, contingência off-line da NF-e e autorização com alerta.
- **NT 2026.003**: leiaute do DANFE em bobina.

A nota leva o grupo `infNFeSupl` com o **QR Code v3** e as **mesmas URLs da NFC-e da UF** (regra ZX02-20, observação 3). Sem o grupo, a SEFAZ rejeita com `394`.

## Montagem do QR Code

O `infNFeSupl` fica fora da assinatura do `infNFe`, então entra depois do `Nfe.montaNfe`, como na NFC-e. Na v4.3.3 as URLs de QR Code e de consulta só existem nas seções de NFC-e do `WebServicesNfe.ini`, então peça a URL com `DocumentoEnum.NFCE`, mesmo sendo NF-e:

```java
import br.com.swconsultoria.nfe.dom.enuns.DocumentoEnum;
import br.com.swconsultoria.nfe.dom.enuns.ServicosEnum;
import br.com.swconsultoria.nfe.util.NFCeUtil;
import br.com.swconsultoria.nfe.util.WebServiceUtil;

// ide.setTpImp("6"); ... restante da NF-e (modelo 55), respeitando as regras abaixo

// Monta e assina o XML
enviNFe = Nfe.montaNfe(config, enviNFe, true);

TNFe.InfNFe infNFe = enviNFe.getNFe().get(0).getInfNFe();
String chave = infNFe.getId().substring(3);
// NF-e com DANFE Simplificado Tipo 2 usa a URL de QR Code da NFC-e da UF (ZX02-20, observação 3)
String urlQrCode = WebServiceUtil.getUrl(config, DocumentoEnum.NFCE, ServicosEnum.URL_QRCODE);

TNFe.InfNFeSupl infNFeSupl = new TNFe.InfNFeSupl();
infNFeSupl.setQrCode(NFCeUtil.getCodeQRCodeV3(chave, infNFe.getIde().getTpAmb(), urlQrCode));
infNFeSupl.setUrlChave(WebServiceUtil.getUrl(config, DocumentoEnum.NFCE, ServicosEnum.URL_CONSULTANFCE));
enviNFe.getNFe().get(0).setInfNFeSupl(infNFeSupl);

// Envia como NF-e
TRetEnviNFe retorno = Nfe.enviarNfe(config, enviNFe, DocumentoEnum.NFE);
```

Na contingência off-line (`tpEmis = 9`), que na NF-e só é aceita com `tpImp = 6` (rejeição `711`), use `NFCeUtil.getCodeQRCodeContingenciaV3` como na [NFC-e em contingência](/nfe/envio#nfc-e-em-contingencia-off-line-tpemis-9).

::: tip Próxima versão
A [PR #379](https://github.com/Samuel-Oliveira/Java_NFe/pull/379), em revisão, faz `WebServiceUtil.getUrl(config, DocumentoEnum.NFE, ServicosEnum.URL_QRCODE)` (e `URL_CONSULTANFCE`) devolver as URLs da NFC-e da UF. Ela também traz `NFCeUtil.montaInfNFeSupl(config, nfe)`, que monta o `infNFeSupl` da NFC-e e da NF-e Tipo 2, on-line ou em contingência, em uma chamada. Enquanto ela não for liberada, use o código acima.
:::

O exemplo [EnvioNfeDanfeSimplificadoTipo2Teste.java](https://github.com/Samuel-Oliveira/Java_NFe/blob/develop/src/test/java/br/com/swconsultoria/nfe/exemplos/EnvioNfeDanfeSimplificadoTipo2Teste.java) mede na SEFAZ os cenários do Tipo 2, um por execução (`-Dcenario`).

## Regras da NT 2026.002 que valem para o Tipo 2

A NT estende ao `tpImp = 6` as regras da NFC-e. A SEFAZ devolve a mesma mensagem da NFC-e, por exemplo "Rejeição: NFC-e com grupo do IPI" numa NF-e. Antes de marcar a nota como Tipo 2, confira:

| Regra | O que a nota Tipo 2 não pode ter | Rejeição |
|---|---|---|
| B09-40 | `dhEmi` com atraso acima de 5 minutos da recepção (emissão on-line) | 704 |
| B10-10 | `dhSaiEnt` (data de entrada/saída) | 705 |
| B11-10 / B11a-10 | operação de entrada (`tpNF=0`) ou interestadual/exterior (`idDest<>1`) | 706 / 707 |
| B25-20 / B25a-10 / B25b-20 | `finNFe<>1`, `indFinal=0`, `indPres` fora de 1, 4 e 5 | 715 / 716 / 717 |
| BA01-10, VC02-04 | documento referenciado (`NFref`, `DFeReferenciado`) | 708 |
| C18-10 | IE de substituto tributário (`emit/IEST`) | 718 |
| F01-10 / G01-10 | local de retirada / de entrega | 669 / 670 |
| I08-150 | CFOP fora de 5101, 5102, 5103, 5104, 5115, 5405, 5656, 5667, 5910 e 5933 (5949 a critério de RS e SP) | 725 |
| I17b-10 | item com `indTot=0` | 774 |
| J01-10, L01-10, LB01-10 | veículo novo, armamento, RECOPI | 736, 738, 348 |
| N12-30 a N12a-91 | CST fora de 00, 20, 40, 41, 60 e 61 (90 a critério da UF), CSOSN fora de 102, 103, 300, 400 e 500 (900 a critério da UF), combinação CST/CSOSN × CFOP fora da tabela, `ICMSPart`, `ICMSST`, ICMS-ST no CST 90/CSOSN 900, MEI fora de CSOSN 102/300 e CFOP 5102 | 766, 741, 383 a 386, 782, 337 |
| NA01-10 | grupo `ICMSUFDest` | 807 |
| O01-10 / P01-10 | grupo do **IPI** / do II, mesmo zerado | 742 / 743 |
| R01-10 / T01-10 | grupo do PIS-ST / da COFINS-ST | 746 / 749 |
| UA01-20 | grupo `impostoDevol` | 390 |
| W16-30 / W16-40 | total acima de R$ 200 mil, ou acima de R$ 10 mil sem CPF/CNPJ do destinatário (limites por UF) | 780 / 750 |
| X02-10 a X25b-10 | `modFrete<>9` fora de entrega a domicílio (`indPres=4`), `retTransp`, `veicTransp`, `reboque`, `vagao`, `balsa` | 753, 755 a 759 |
| Y01-10 | grupo de cobrança (`cobr`) | 760 |
| ZB01-10 / ZC01-10 | grupo de compra / de aquisição de cana | 762 / 763 |
| ZX02-10 | sem o `infNFeSupl` / QR Code | 394 |

Em homologação, o `xProd` do primeiro item tem de ser `NOTA FISCAL EMITIDA EM AMBIENTE DE HOMOLOGACAO - SEM VALOR FISCAL` (I04-10, rejeição `373`).

::: warning Destinatário
A NT só exige o destinatário em venda não presencial (`indPres=4`, E01-20) ou acima de R$ 10 mil. Em GO homologação, porém, a nota sem destinatário foi rejeitada com `719`. Informe o CPF/CNPJ do consumidor.
:::

A NF-e de saída também não pode referenciar uma NF-e Tipo 2 (BA02-35/VC02-40, rejeição `679`), salvo devolução e complementar. Em produção, a partir de 14/12/2026.

## Impressão

A partir da v4.3.2, o `ImpressaoDanfeV2Util` imprime a nota com `tpImp=6` em bobina de 80 mm (template `danfe-bobina`), com o QR Code lido do `infNFeSupl/qrCode` do XML:

```java
ImpressaoDanfeV2DTO impressao = ImpressaoDanfeV2Util.impressaoPadraoNFe(xmlAutorizado);
byte[] pdf = ImpressaoDanfeV2Util.impressaoPdfByte(impressao);
```

A impressão não monta o QR Code: ela só lê o que está no XML. Sem o `infNFeSupl` (por exemplo, numa prévia antes da assinatura), o cupom sai sem QR Code. Para o DANFE A4 de uma NF-e Tipo 2, informe `ImpressaoDanfeV2Util.TEMPLATE_PADRAO` em `impressao.setTemplate(...)`. Mais opções em [DANFE v2](/nfe/impressao-danfe-v2).

## Testes na SEFAZ (homologação)

GO em 23/11/2026, com o exemplo da lib; RS em 10/12/2026, com a v4.3.3 em um emissor real. Dados do emitente e do destinatário ocultados nos prints.

| UF | Cenário | cStat |
|---|---|---|
| GO | Tipo 2 on-line, com destinatário | 100 |
| GO | Tipo 2 em contingência off-line (`tpEmis=9`, QR Code assinado) | 100 |
| GO | Tipo 2 sem destinatário | 719 |
| GO | Tipo 2 sem `infNFeSupl` | 394 |
| GO | Tipo 2 com `indFinal=0` | 716 |
| GO | `tpEmis=9` com `tpImp=1` | 711 |
| RS | Tipo 2 com `dhSaiEnt` | 705 |
| RS | Tipo 2 com grupo do IPI (IPINT, sem valor) | 742 |
| RS | Tipo 2 on-line, ajustada às regras acima | 100 |

No RS, a NF-e autorizada saiu em bobina com o QR Code. A URL do QR Code (`https://www.sefaz.rs.gov.br/NFCE/NFCE-COM.aspx?p=<chave>|3|2`, a mesma da NFC-e) abriu a nota no portal da SEFAZ.

<div style="display: flex; gap: 16px; flex-wrap: wrap; align-items: flex-start">
  <figure style="margin: 0; flex: 1 1 280px">
    <img src="/img/nfe/danfe-simplificado-tipo2/01-danfe-tipo2-bobina-rs.png" alt="DANFE Simplificado Tipo 2 em bobina, autorizado em homologação no RS" />
    <figcaption>DANFE Simplificado Tipo 2 autorizado (RS). QR Code borrado de propósito.</figcaption>
  </figure>
  <figure style="margin: 0; flex: 1 1 280px">
    <img src="/img/nfe/danfe-simplificado-tipo2/02-sefaz-rs-pagina-do-qrcode.png" alt="Página da SEFAZ RS aberta pela URL do QR Code" />
    <figcaption>Página da SEFAZ RS aberta pela URL do QR Code: a SEFAZ usa a página da NFC-e.</figcaption>
  </figure>
</div>

Rejeições do RS antes de ajustar a nota às regras da NT (a mensagem é a da NFC-e):

![Rejeição 705: data de entrada/saída](/img/nfe/danfe-simplificado-tipo2/03-rejeicao-705-dhsaient.png)

![Rejeição 742: grupo do IPI](/img/nfe/danfe-simplificado-tipo2/04-rejeicao-742-ipi.png)
