```js
const { CfdiData, GenericCfdiTranslator, installPdfMake, PdfMakerBuilder } = require('@nodecfdi/cfdi-to-pdf');
const { install, XmlNodeUtils } = require('@nodecfdi/cfdiutils-common');
const { DOMImplementation, XMLSerializer, DOMParser } = require('@xmldom/xmldom');
const PdfPrinter = require('pdfmake');

const fonts = {
    Courier: {
        normal: 'Courier',
        bold: 'Courier-Bold',
        italics: 'Courier-Oblique',
        bolditalics: 'Courier-BoldOblique'
    },
    Helvetica: {
        normal: 'Helvetica',
        bold: 'Helvetica-Bold',
        italics: 'Helvetica-Oblique',
        bolditalics: 'Helvetica-BoldOblique'
    },
    Times: {
        normal: 'Times-Roman',
        bold: 'Times-Bold',
        italics: 'Times-Italic',
        bolditalics: 'Times-BoldItalic'
    },
    Symbol: {
        normal: 'Symbol'
    },
    ZapfDingbats: {
        normal: 'ZapfDingbats'
    }
};

install(new DOMParser(), new XMLSerializer(), new DOMImplementation());
installPdfMake(new PdfPrinter(fonts));

/**
 * Function to validate args
 *
 * @param {Record<string,unknown>} args
 */
const validateSchema = (args) => {
    const schemasFields = [
        {
            field: 'xmlBase64',
            type: 'string',
            required: true
        },
        {
            field: 'urlCode',
            type: 'string',
            required: false
        },
        {
            field: 'cadenaOrigen',
            type: 'string',
            required: false
        },
        {
            field: 'logo',
            type: 'string',
            required: true
        }
    ];

    for (const schema of schemasFields) {
        const field = args[schema.field];

        // Validate required
        if (schema.required && !field) {
            throw new Error(`El campo ${schema.field} es requerido.`);
        }

        // Validate type
        if (field && typeof field !== schema.type) {
            throw new Error(`El campo ${schema.field} no es ${schema.type}.`);
        }
    }
};

/**
 * Send error message
 *
 * @param {string} message
 * @param {number} code
 * @returns
 */
const errorMessage = (message, code = 400) => {
    return {
        error: {
            statusCode: code,
            body: {
                message
            }
        }
    }
};


/**
 * Sentry main function
 *
 * @param {Record<string,unknown>} args - injected by DO
 */
const main = async (args) => {
    try {
        validateSchema(args);
    } catch (e) {
        return errorMessage(e.message);
    }

    /** @type {string|undefined}  */
    let comprobante;
    try {
        const decodedXml = Buffer.from(args.xmlBase64, "base64").toString('utf-8');
        comprobante = XmlNodeUtils.nodeFromXmlString(decodedXml);
    } catch (e) {
        return errorMessage('Xml inválido, el xml no pudo ser leido.');
    }

    try {
        const cfdiData = new CfdiData(comprobante, args.urlCode ?? null, args.cadenaOrigen ?? null, args.logo);
        const builder = new PdfMakerBuilder(new GenericCfdiTranslator(), { font: 'Helvetica' });
        const base64 = await builder.buildBase64(cfdiData);
        return {
            body: {
                pdfBase64: base64,
                message: 'PDF generado'
            }
        };
    } catch (e) {
        return errorMessage('Error al procesar el xml y generar el pdf.', 420);
    }
};

exports.main = main;
```
