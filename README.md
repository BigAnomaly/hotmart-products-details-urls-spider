[Hotmart Products Details Urls Spider](https://apify.com/getdataforme/hotmart-products-details-urls-spider?fpr=data)

## Description

Efficiently scrape comprehensive product details from Hotmart URLs, including names, descriptions, ratings, prices, and reviews. Ideal for market research, competitive analysis, and automation. Features robust error handling, batch processing, and clean JSON output for seamless integration....

---

# Hotmart Products Details Urls Spider

The Hotmart Products Details Urls Spider is a powerful Apify Actor designed to extract comprehensive product details from Hotmart marketplace URLs. It efficiently scrapes key information such as product names, descriptions, ratings, prices, and more, enabling users to gather valuable data for analysis and automation. This tool is ideal for anyone needing structured insights from Hotmart's digital product ecosystem without manual effort.

## Features

- **Efficient Scraping**: Quickly extracts detailed product information from multiple Hotmart URLs in a single run.
- **Comprehensive Data**: Captures essential fields including product ID, ratings, reviews, pricing, and descriptions.
- **High Reliability**: Built with robust error handling to ensure consistent data extraction even from dynamic web pages.
- **Flexible Input**: Accepts an array of URLs, allowing batch processing for large-scale data collection.
- **Structured Output**: Delivers clean, JSON-formatted results ready for integration into databases or analytics tools.
- **Performance Optimized**: Handles multiple URLs concurrently for faster execution and minimal resource usage.
- **User-Friendly**: Simple configuration with clear input parameters and detailed logging for monitoring progress.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | Yes (min 1 item) | An array of Hotmart product URLs to scrape. Each URL must be a valid HTTP/HTTPS link pointing to a product page. | ["[https://hotmart.com/pt-br/marketplace/produtos/curso-fl-studio-20/U8041075C](https://hotmart.com/pt-br/marketplace/produtos/curso-fl-studio-20/U8041075C)", "[https://hotmart.com/pt-br/marketplace/produtos/curso-de-violao-metodo-triade-completo-heitor-castro/P13054355S](https://hotmart.com/pt-br/marketplace/produtos/curso-de-violao-metodo-triade-completo-heitor-castro/P13054355S)"] |

## Example Usage

To run the Actor, provide the input parameters in JSON format:

```
{
  "Urls": [
    "https://hotmart.com/pt-br/marketplace/produtos/evolua-no-cavaquinho-em-21-dias/H21311923R",
    "https://hotmart.com/pt-br/marketplace/produtos/curso-fl-studio-20/U8041075C",
    "https://hotmart.com/pt-br/marketplace/produtos/curso-de-violao-metodo-triade-completo-heitor-castro/P13054355S"
  ]
}
```

Example output:

```
[
  {
    "product_name": "Evolua no Cavaquinho em 21 dias ",
    "language": "PT_BR",
    "category": "music_and_arts",
    "description": "Herculano Ensina é muito mais que um curso, é uma visão totalmente diferente daquele pensamento antiquado e limitador que o cavaquinho só pode isso ou aquilo! Ao longo de 2 décadas desenvolvi um estilo único desse instrumento maravilhoso, e resolvi compartilhar essa visão com vocês . \nNesse primeiro curso, trabalho com exercícios de digitação, usando métodos que eu mesmo desenvolvi. Além disso, ensino as técnicas que utilizo para solos, algumas delas também desenvolvidas por mim.\nPara os iniciantes , tem um módulo totalmente focado em batidas e acordes. \nAlém do conteúdo online, todos os que comprarem o curso terão acesso a um grupo fechado no telegram, onde irei dar total suporte. Será nossa ferramenta de interação, onde irei entender a dificuldade de cada um para assim ajudá-los conforme sua a necessidade individual, além de criar novos cursos.\n",
    "product_id": 586260,
    "rating": "4.7",
    "number_of_reviews": 282,
    "well_evaluated": true,
    "url": "https://hotmart.com/pt-br/marketplace/produtos/evolua-no-cavaquinho-em-21-dias/H21311923R",
    "price": 44,
    "currency": "USD",
    "actor_id": "MMxoJxi8BjbeF8xUb",
    "run_id": "4sC19N08ToiN7PbWb"
  },
  {
    "product_name": "Produção Musical 2.0",
    "language": "PT_BR",
    "category": "music_and_arts",
    "description": "Você aprenderá a como produzir cada sessão de uma faixa, elementos que fazem parte de cada estrutura, criar transições, drops impactantes, e transformar seus loops em uma track finalizada.\nVocê aprenderá diversas técnicas que utilizamos para conectar cada estrutura de uma música, seja com vocais, instrumentos percussivos, fx, criar pausas, tensões e muito mais...",
    "product_id": 235465,
    "rating": "4.8",
    "number_of_reviews": 55,
    "well_evaluated": true,
    "url": "https://hotmart.com/pt-br/marketplace/produtos/curso-fl-studio-20/U8041075C",
    "price": 10,
    "currency": "USD",
    "actor_id": "MMxoJxi8BjbeF8xUb",
    "run_id": "4sC19N08ToiN7PbWb"
  },
  {
    "product_name": "Curso de Violão Método Tríade COMPLETO - Heitor Castro",
    "language": "PT_BR",
    "category": "music_and_arts",
    "description": "Toque violão e aprenda se divertindo com o curso LÍDER BRASIL em Ensino Musical à Distância. \n\nMÉTODO TRÍADE: Absolutamente Tudo Que Você Precisa Para Tocar Praticamente Qualquer Música Popular No Violão \n\nSem Ser \"Escravo Das Cifras\", Tocando mais do que está escrito na Cifra e Começando a Tirar Músicas de Ouvido   Mesmo Com Pouco Tempo Para Praticar\n\nAprovado por mais de 59.000 mil alunos, este é o mesmo método que me fez avançar exponencialmente na arte de tocar violão. \n\n--- \n\nHeitor Castro é professor de músicas e proprietário da rede de escolas de músicas Mais Que Música.\n\nAos 25 anos, ele chegou aos Estados Unidos, onde estudou durante um ano no GIT (Guitar Institute of Tecnology) em Hollywood, graduando-se com HONORS, marca que apenas 28 dos 630 alunos conseguiram alcançar.\n\nÉ mencionado com frequência em grandes veículos de comunicação, como O Globo, o jornal O Estado de S. Paulo e muitos outros.\n\nHá anos é Líder Brasil em Ensino Musical à Distância. Já vendeu mais  179.000 cursos.",
    "product_id": 374980,
    "rating": "4.9",
    "number_of_reviews": 847,
    "well_evaluated": true,
    "url": "https://hotmart.com/pt-br/marketplace/produtos/curso-de-violao-metodo-triade-completo-heitor-castro/P13054355S",
    "price": 254,
    "currency": "USD",
    "actor_id": "MMxoJxi8BjbeF8xUb",
    "run_id": "4sC19N08ToiN7PbWb"
  }
]
```

## Use Cases

- **Market Research**: Analyze trends in digital product categories on Hotmart to identify popular niches.
- **Competitive Intelligence**: Monitor competitors' product offerings, pricing, and customer feedback.
- **Price Monitoring**: Track price changes across multiple products for dynamic pricing strategies.
- **Content Aggregation**: Collect product descriptions and details for content creation or database building.
- **Academic Research**: Study consumer behavior and product performance in online marketplaces.
- **Business Automation**: Automate data extraction for e-commerce dashboards or reporting tools.

## Installation and Usage

1. Search for "Hotmart Products Details Urls Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The Actor outputs an array of JSON objects, each representing a scraped product. Key fields include:

- `product_name`: The name of the product.
- `language`: Language code (e.g., PT_BR).
- `category`: Product category (e.g., music_and_arts).
- `description`: Detailed product description.
- `product_id`: Unique product identifier.
- `rating`: Average user rating as a string.
- `number_of_reviews`: Total number of reviews.
- `well_evaluated`: Boolean indicating if the product is highly rated.
- `url`: Original product URL.
- `price`: Product price as a number.
- `currency`: Currency code (e.g., USD).
- `actor_id` and `run_id`: Metadata for the Apify run.

Results are reliable and structured for easy parsing.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!

---