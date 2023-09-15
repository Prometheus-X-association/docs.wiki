The catalog is responsible for storing information about data ecosystems, datasets and service offerings, allowing users to discover, access and utilize resources. To ensure interoperability and compliance with the IDS specification, the catalog must adhere to the Catalog Protocol described in the IDSA documentation.


In line with the protocol, resources within the catalog are described using the W3C DCAT v3 (Data Catalog Vocabulary) standard and serialized into JSON-LD format. This choice of standards ensures compatibility and consistency across different systems and allows for easy integration with other IDS components and systems. By utilizing DCAT v3 and JSON-LD, the catalog enables comprehensive and machine-readable descriptions of data ecosystems, data offerings and service offerings facilitating effective resource discovery and access.


## Data Ecosystem Self Description
The Data Ecosystem Self Description is described using the W3C DCAT v3 (Data Catalog Vocabulary) standard. It can be serialized into JSON-LD format, allowing for easy interchange and integration with other systems. It aligns with the Gaia-X participant ontology and Gaia-X description of resources which also use JSON-LD format.

The serialization from W3C DCAT v3 to JSON-LD compact form should be done as specified in the JSON-LD 1.1 Processing Algorithms and API.
Role & Obligations Repository: the Rolebook
The Rolebook takes the form of a public GitHub / GitLab repository, maintained by Prometheus-X, serving as a centralized hub for standardized interfaces on roles and obligations for a data ecosystem. This repository acts as a comprehensive resource accessible to data ecosystem orchestrators, providing them with a basis for defining and assigning roles and responsibilities to the participants of their ecosystems.

With the Role Repository as a public resource, data ecosystem orchestrators benefit from a shared knowledge base and best practices. They can easily explore existing role interfaces, customize and adapt them to their specific ecosystem requirements and contribute back to the registry with their own insights and enhancements. This collaborative approach promotes consistency, interoperability and efficiency across the data ecosystems.

## Role Registry
The Role Registry is a database issued by the Catalog Service. It implements the interfaces and models described in the Roles & Obligations Prometheus-X Repository and makes the standard roles and obligations available to the Catalog users.

The interaction with the Role Registry is handled through an HTTP REST API. A GET request on /roles for example would trigger the Role Registry to fetch the standard roles in the database and respond with the roles in a JSON-LD format.
Data Ecosystem Standard Descriptions

The Standard Descriptions component serves as a repository for predefined descriptions of business models, purposes, and datasets within the data ecosystem. These descriptions are represented using JSON-LD, ensuring consistency and interoperability across the ecosystem. 
The Standard Descriptions repository is housed within a public GitHub / GitLab repository maintained by Prometheus-X, serving as a central hub for pre-set interfaces and descriptions.

By maintaining the repository, Prometheus-X ensures that participants have a reliable and up-to-date source of information. The repository serves as a reference point for establishing best practices, ensuring consistency, and promoting interoperability across data ecosystems.
Data Ecosystem Manager
The Data Ecosystem Manager is an API that allows for the generation, request, and modification of data ecosystem self-descriptions. It provides a REST API interface, enabling participants to programmatically interact with the manager for self-description management tasks. The Data Ecosystem Manager empowers participants to dynamically create, update, and retrieve self-descriptions, ensuring the agility and adaptability of the data ecosystem.

## Data Ecosystem Manager

The Data Ecosystem Manager is an API that allows for the generation, request, and modification of data ecosystem self-descriptions. It provides a REST API interface, enabling participants to programmatically interact with the manager for self-description management tasks. The Data Ecosystem Manager empowers participants to dynamically create, update, and retrieve self-descriptions, ensuring the agility and adaptability of the data ecosystem.
![ecosystem-manager](https://github.com/Prometheus-X-association/docs/assets/54702474/9cd5029b-bcfd-4acd-8675-1d2a1185e411)

## Data Ecosystem Admin Interface
The Data Ecosystem Admin Interface is a user interface (UI) built on top of the REST API of the Data Ecosystem Manager. Utilizing web technologies, it offers a user-friendly interface for data ecosystem administrators to manage their respective ecosystems. The Admin Interface provides functionalities for creating, editing, and viewing self-descriptions, ensuring seamless administration of the data ecosystem.

## Data Ecosystem Catalog API
The Data Ecosystem Catalog API is a REST API that enables communication, discovery, and browsing of resources within the catalog. Participants can use the API to search, access, and interact with resources available in the catalog, leveraging standard HTTP methods and response formats. The Catalog API provides endpoints for querying and retrieving metadata about data offerings, services, and other relevant resources.
Protocol

Following the IDSA Catalog Protocol guidelines, the Catalog API supports the CatalogRequestMessage which is sent by the consumer to the catalog service. The CatalogRequestMessage may include a filter property for implementing implementation-specific query or filter expressions supported by the catalog service. The service must respond to the CatalogRequestMessage with a Catalog, which contains all the offered assets that the requester should see. The response includes a Catalog schema to the defined message format.

In addition, the catalog API also supports the CatalogError message, which is used when an error occurs after a CatalogRequestMessage and the provider is unable to provide the catalog to the requester. The CatalogError message enables appropriate handling of errors and responses in case of failures and exceptions.
![catalog-api](https://github.com/Prometheus-X-association/docs/assets/54702474/9cf97db6-cdb5-4de1-97bf-85bb2aff3ac2)

### Catalog Request Message example (source IDSA)
```json
{
  "@context": "https://w3id.org/dspace/v0.8/context.json",
  "@type": "dspace:CatalogRequestMessage",
  "dspace:filter": {}
}
```

### Catalog Response Example
```json
{
  "@context": "https://w3id.org/dspace/v0.8/context.json",
  "@id": "urn:uuid:3afeadd8-ed2d-569e-d634-8394a8836d57",
  "@type": "dcat:Catalog",
  "dct:title": "Data Provider A Catalog",
  "dct:description": "A catalog of data items",
  "dct:publisher": "Data Provider A",
  "dcat:keyword": ["traffic", "government"],
  "dcat:service": [
    {
      "@id": "urn:uuid:4aa2dcc8-4d2d-569e-d634-8394a8834d77",
      "@type": "dcat:DataService",
      "dct:terms": "dspace:connector",
      "dct:endpointUrl": "https://provder-a.com/connector"
    }
  ],
  "dcat:dataset": [
    {
      "@id": "urn:uuid:3dd1add8-4d2d-569e-d634-8394a8836a88",
      "@type": "dcat:Dataset",
      "dct:title": "Traffic Data",
      "dct:description": "Traffic data sample extract",
      "dcat:keyword": ["traffic"],
      "odrl:hasPolicy": [
        {
          "@context": {
            "@vocab": "https://www.w3.org/TR/odrl-model/"
          },
          "@id": "urn:uuid:2828282:3dd1add8-4d2d-569e-d634-8394a8836a88",
          "permission": [
            {
              "action": "use",
              "constraint": [
                {
                  "leftOperand": {
                    "@value": "spatial"
                  },
                  "rightOperand": {
                    "@value": "EU"
                  },
                  "operator": "EQ"
                }
              ],
              "duty": []
            }
          ],
          "prohibition": [],
          "obligation": []
        }
      ],
      "dcat:distribution": [
        {
          "@type": "dcat:Distribution",
          "dct:format": "dspace:s3+push",
          "dcat:accessService": "urn:uuid:4aa2dcc8-4d2d-569e-d634-8394a8834d77"
        }
      ]
    }
  ]
}

```

The Data Ecosystem Catalog API adheres to the DCAT vocabulary mapping which describes how the Internation Data Spaces (IDS) Information Models maps to DCAT resources. It defines the structure and attributes of the Asset Entry, Distributions, and DataService within the catalog. The API ensures compatibility and interoperability between IDS and DCAT resources, enabling effective integration and data exchange.

To ensure technical considerations, the Data Ecosystem Catalog API supports queries and filter expressions as an implementation-specific feature. It is expected that query capabilities will be implemented by the consumer against the results of a CatalogRequestMessage, allowing client-side querying and periodic crawling of provider catalog services.

## Security

Security is an important consideration for catalog services, and while not mandatory, it is expected that catalog services implement access control mechanisms. Catalog services may require consumers to include a security token along with the CatalogRequestMessage, and the specifics of token inclusion and verification can be found in the relevant catalog binding specification.

## Data Ecosystem Catalog Interface

The Data Ecosystem Catalog Interface is a user interface (UI) built on top of the Catalog API. It serves as the front-end component that presents the resources available in the catalog to users, facilitating resource discovery and exploration. The Catalog Interface utilizes web technologies to deliver an intuitive and user-friendly interface for browsing and interacting with catalog resources.

## Data Ecosystem Matcher

The Data Ecosystem Matcher is a component that runs a matching logic and provides matching capabilities between data ecosystems and relevant data offerings or service offerings. It exposes its functionality through a REST API, allowing participants to access the matching service programmatically. The Matcher employs advanced algorithms and criteria to analyze the characteristics and requirements of data ecosystems, providing suitable matches with relevant offerings.

## Catalog Protocol
![catalog-protocol](https://github.com/Prometheus-X-association/docs/assets/54702474/5985ceb2-c1b5-4b4f-8cf6-a401d94a9daa)
[(View full size)](https://sequencediagram.org/index.html?presentationMode=readOnly#initialData=IYYwLg9gTgBARAURBAzgTxWApgWxgQQBMcBLAOzhmBRi2ACh6AHYKMEkElsseAEWBhgMJKgzY8AJQgAbLDElYA5iUxQ0lajEJYoUZq3aduvOAKEjk6TLhgBlIWUKtCMPlhQgoXdhDIpNGh0UQgM2Di5gHngAYUFgGQglAgAFAElAqiYSMKNI6LN4yzEbPHwQEA8UaEydBhZw4yjTc2FRawkYOKFE5LSeXQAzUCxarE5ciJN+IvbxWwBZQRAAC10xnEmmgrtdADcOeRSoCAOdKEyUJi38lqLj05Jz2uv6OhgAWgA+LJIALgUylU2FgrWKHVw9DIEGwMFOulowAANL8AQBVFAeGAAdQAzDE3DF8AAVGB7XEAHTIg2gMCgQJs3jIyTAa20RXGJQkjHe31RMAeZ3kuxkgw+7k83iYvjIUJh8nhsDoKOA2XRmJoACk7AB5AByHwAMnwqTTYJjRR9gl4fCQ-DzgN9zlA-ooVIy6bIsVFXBAAEYyEhKQR2-xy2GKxEo53qrHa-VGvgwM04QSMK5OjyEP58VTIPYIhw+lzaDw26WhmhmmCYqAHSp0hlgKAhvxUgDiCFJAHpa-WPPRgoQPt8rn9dnXDjRMMWoK5rVKZTQABTxg3GgCU6aYmZCObzkaLThLC9tfirtOcQkxvHp7ubrbIHa7MG7V+oWDAKEHWZHXzHrQ3jWjjOHOpaSme-gwKuurrnwW70Fcnw-Kq-yAvehb7IcMA6oMgy6OQSjhgqBbmkwKpqjAGJYniBJ8ESpLkqatJ3sCBHMjWWENhAeHsUo36DkwyH8m6bGgkUuH4UyRHQhGpHaOR-LUTQtGEiSZKUtSLFNnx7IWDxUmEQJSF8jonAArmniRoo1QAK5QJUAmCcJZloZZ+YIjZED2Y5P6cMJqEAoozYkFgBaAnZDnyBK5ZLsRcLyYQimBcpCgIHYpL4OkybaZFlRUoQB6kWgVBOI2IVhQk0GqfR6nkghJk-HUQVYAAjrZHi8JAMCahA5DgvMmyySRCJXNGdCxip+IwAAagRgwkMAAbyDE9I6Dwi0yCgzGwPS7WdYRMDdQAVn1ZBHWynIQpszmmRNgL7ZgR0QD1Z0DaU8WRkl43AJNOLTXN3gLUtchdGtWAbQk21abtbUdZgh0nW9rLyFdg2MDoeB8oFMBLGAqzvZ0IpijFi6hjAADuJCshF3lRW4ZZk+en2JbgFFoalIC2ZgEB4Km+MrIdvQcDtMD86sh0WmKp4Vn4lPUysjZ5fIMtLkAA)