```js
const {
    CfdiData,
    PdfMakerBuilder,
    GenericCfdiTranslator,
} = require("@nodecfdi/cfdi-to-pdf");
const { XmlNodeUtils } = require("@nodecfdi/cfdiutils-common");

/**
 * Function for validate fields
 * 
 * @param {any} field 
 * @param {string} name 
 * 
 * @throws {Error} On failed not string
 */
const isString = (field, name) => {
    if (typeof field !== 'string') {
        throw new Error(`El campo ${name} no es un string`);
    }
};

async function main(args) {
    try {
        isString(args.xmlBase64, 'xmlBase64');
        isString(args.urlCode, 'urlCode');
        isString(args.cadenaOrigen, 'cadenaOrigen');
        isString(args.logo, 'logo');
    }catch(e){
        return {
            error: {
                statusCode: 400,
                body: {
                    message: e.message,
                },
            },
        };
    }

    let comprobante;
    try {
        const decodedXml = Buffer.from(args.xmlBase64, "base64").toString(
            "utf-8"
        );
        comprobante = XmlNodeUtils.nodeFromXmlString(decodedXml);
    } catch (e) {
        return {
            error: {
                statusCode: 400,
                body: {
                    message: "Xml inválido, el xml no pudo ser leido",
                },
            },
        };
    }

    try {
        const cfdiData = new CfdiData(
            comprobante,
            args.urlCode,
            args.cadenaOrigen,
            args.logo
        );
        const builder = new PdfMakerBuilder(new GenericCfdiTranslator());
        const base64 = await builder.buildBase64(cfdiData);
        return {
            body: {
                pdfBase64: base64,
                message: "PDF generado",
            },
        };
    } catch (e) {
        return {
            error: {
                statusCode: 420,
                body: {
                    message: "Error al procesar el xml, y generar el pdf",
                },
            },
        };
    }
}

exports.main = main;
```
