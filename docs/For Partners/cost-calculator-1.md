---
title: '[In Progress] Cost Calculator'
excerpt: >-
  In this guide, you will learn how to:


  - Calculate the total cost of employment with the optionality to
  include/exclude benefits and detailed cost breakdown
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# Before you get started

Before you get started, ensure that

- You have valid credentials. For more details, visit [Authorization for Partners](doc:authentication-for-partners).
- You have a valid access token using the `client_credentials` grant. For more details, visit [Client Credentials Flow for Partners](doc:client-credentials-flow-for-partners).

<br />

# Listing Countries and respective slugs

For this example, we will take UK as an example. Assuming the user selected UK as the country, partners should fetch this endpoint to list countries and retrieve below parameters

`currency.slug; region_slug`

```
{
            "code": "GBR",
            "name": "United Kingdom (UK)",
            "currency": {
                "code": "GBP",
                "name": "United Kingdom Pound Sterling",
                "symbol": "£",
                "slug": "gbp-d117c65f-a224-4a29-8652-fd7b7ff746e9"
            },
            "region_slug": "474e92f7-e88d-4847-b861-35a2d81884cf",
            "child_regions": [],
            "has_additional_fields": true,
            "availability": "active",
            "original_country_slug": "united-kingdom-uk--0babcc5e-dfc8-44d2-b04a-0bed4473448d"
        },
```

# Including Benefits

If partners want to also include the Benefits in the Cost Estimation, another endpoint will need to be called that retrieves the benefits and any other required fields.

`v1/cost-calculator/regions/474e92f7-e88d-4847-b861-35a2d81884cf/fields` request results in a larger output, for this example we can use parts of it as below to understand what is needed from this response:

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/9c4c74597909de03e49e3fba649a066bbab939051fab1748fff57a0045700a0e-image.png",
        null,
        ""
      ],
      "align": "center"
    }
  ]
}
[/block]


## Required Sections

The output contains the "required" object that tells us which of the available Benefits types are required to be selected by the employee to proceed further. In this case all 3 are required.

`"required": [  
                        "benefit-acfe1bee-f7b0-4462-b039-ff2b09d82c30",  
                        "benefit-d4446a62-e587-4c66-bc1e-63df4d6bb053",  
                        "benefit-2b85e1f9-f22b-47e6-9f90-65c0096d405b"  
                    ],`

## Identifying the Benefits Slugs

We need the benefit_group_slug and benefit_tier_slug behind each type of the Benefit selected by the user. In this case we will need all 3 types of Benefits' slugs.

### Health Insurance example:

- benefit_group_slug: `benefit-d4446a62-e587-4c66-bc1e-63df4d6bb053`
- benefit_tier_slug: `c9bdad71-670b-4704-bc90-c8f7173e22da` for `Family - Allianz Standard 2024 (Family) - 166 USD - 326 USD/mo`

```json Health Insurance Example
"benefit-d4446a62-e587-4c66-bc1e-63df4d6bb053": {
                            "description": "In United Kingdom (UK), employers have the option to offer Health Insurance.",
                            "oneOf": [
                                {
                                    "const": "c9bdad71-670b-4704-bc90-c8f7173e22da",
                                    "title": "Family - Allianz Standard 2024 (Family) - 166 USD - 326 USD/mo"
                                },
                                {
                                    "const": "7d1a8e62-89e0-4f7a-95d4-8ba86032513b",
                                    "title": "Family - Allianz Premium 2024 (Family) - 210 USD - 414 USD/mo"
                                },
                                {
                                    "const": "5855afb9-5f69-4819-be1a-2bf7651b95ed",
                                    "title": "Single - Allianz Premium 2024 (Employee Only) - 142 USD/mo"
                                },
                                {
                                    "const": "6536e182-acfb-4c58-b1b2-b0e4ace371d5",
                                    "title": "Single - Allianz Standard 2024 (Employee Only) - 113 USD/mo"
                                },
                                {
                                    "const": "none",
                                    "title": "I don't want to offer this benefit"
                                }
                            ],
                            "title": "Health Insurance",
                            "type": "string",
                            "x-jsf-presentation": {
                                "inputType": "select"
                            }
                        }
```
```typescript Complete Output
{
    "data": {
        "version": 7,
        "schema": {
            "additionalProperties": false,
            "properties": {
                "benefits": {
                    "description": "<div><a href='https://remote.com/benefits-guide/united-kingdom' target='_blank'>Learn more about benefits in United Kingdom (UK)</a></div>",
                    "properties": {
                        "benefit-2b85e1f9-f22b-47e6-9f90-65c0096d405b": {
                            "description": "In United Kingdom (UK), employers have the option to offer Mental Health Program.",
                            "oneOf": [
                                {
                                    "const": "987150ba-1788-4a34-b423-bd86c0a35c7a",
                                    "title": "Basic Mental Health Program - 3.00 USD/mo"
                                },
                                {
                                    "const": "3a39fc5d-4c31-408d-9a91-5d4fda48e474",
                                    "title": "Standard Mental Health Program - 8.47 USD/mo"
                                },
                                {
                                    "const": "b0f91ca9-b5c3-402e-8ac0-21acab5b07a9",
                                    "title": "Premium Mental Health Program - 22.70 USD/mo"
                                },
                                {
                                    "const": "c4b3a8fc-de43-4605-9843-9b3295a87c80",
                                    "title": "Platinum Mental Health Program - 35.83 USD/mo"
                                },
                                {
                                    "const": "a35e4694-6222-48f1-bbdc-de664c6d9a0e",
                                    "title": "Plus Mental Health Program - 15.70 USD/mo"
                                },
                                {
                                    "const": "none",
                                    "title": "I don't want to offer this benefit"
                                }
                            ],
                            "title": "Mental Health Program",
                            "type": "string",
                            "x-jsf-presentation": {
                                "inputType": "select"
                            }
                        },
                        "benefit-acfe1bee-f7b0-4462-b039-ff2b09d82c30": {
                            "description": "In United Kingdom (UK), employers have the option to offer Life Insurance.",
                            "oneOf": [
                                {
                                    "const": "5a2f2b96-bfd9-41af-ba27-1e7498da25af",
                                    "title": "Comprehensive - Life, Accidental Death & Permanent Disability - $50k - 12.04 USD/mo"
                                },
                                {
                                    "const": "059ccca5-d4a8-4d37-9371-4af4098fa15b",
                                    "title": "Comprehensive - Life, Accidental Death & Permanent Disability - $400k - 96.28 USD/mo"
                                },
                                {
                                    "const": "5ea01a72-10f9-4a0e-b22b-4ff3aa31661f",
                                    "title": "Comprehensive - Life, Accidental Death & Permanent Disability - $500k - 120.36 USD/mo"
                                },
                                {
                                    "const": "0eb444db-8283-412f-86af-aaf77f1b030e",
                                    "title": "Comprehensive - Life, Accidental Death & Permanent Disability - $100k - 24.08 USD/mo"
                                },
                                {
                                    "const": "ba51b6ff-8956-42b4-9c2e-af429c88a3c9",
                                    "title": "Comprehensive - Life, Accidental Death & Permanent Disability - $200k - 48.14 USD/mo"
                                },
                                {
                                    "const": "87172203-ba62-44bf-be33-e9c7b53ccc4d",
                                    "title": "Comprehensive - Life, Accidental Death & Permanent Disability - $600k - 144.43 USD/mo"
                                },
                                {
                                    "const": "ecf337b8-ab37-4420-9da7-307b9e0c3aa9",
                                    "title": "Basic - Life Insurance - $50K - 5.64 USD/mo"
                                },
                                {
                                    "const": "cffc8337-d129-4eca-82b2-0181c34acce6",
                                    "title": "Basic - Life Insurance - $100K - 11.28 USD/mo"
                                },
                                {
                                    "const": "105ad541-788d-420e-9f4f-62348fe52b7f",
                                    "title": "Basic - Life Insurance - $200K - 22.56 USD/mo"
                                },
                                {
                                    "const": "3a192b1c-8a03-4368-a33a-eaf4b142b0e7",
                                    "title": "Basic - Life Insurance - $400K - 45.12 USD/mo"
                                },
                                {
                                    "const": "37f9868b-6178-457a-a061-b928a450bdb8",
                                    "title": "Basic - Life Insurance - $500K - 56.40 USD/mo"
                                },
                                {
                                    "const": "63895a4f-6ae9-4234-a9ed-1937289f56bf",
                                    "title": "Basic - Life Insurance - $600K - 67.68 USD/mo"
                                },
                                {
                                    "const": "none",
                                    "title": "I don't want to offer this benefit"
                                }
                            ],
                            "title": "Life Insurance",
                            "type": "string",
                            "x-jsf-presentation": {
                                "inputType": "select"
                            }
                        },
                        "benefit-d4446a62-e587-4c66-bc1e-63df4d6bb053": {
                            "description": "In United Kingdom (UK), employers have the option to offer Health Insurance.",
                            "oneOf": [
                                {
                                    "const": "c9bdad71-670b-4704-bc90-c8f7173e22da",
                                    "title": "Family - Allianz Standard 2024 (Family) - 166 USD - 326 USD/mo"
                                },
                                {
                                    "const": "7d1a8e62-89e0-4f7a-95d4-8ba86032513b",
                                    "title": "Family - Allianz Premium 2024 (Family) - 210 USD - 414 USD/mo"
                                },
                                {
                                    "const": "5855afb9-5f69-4819-be1a-2bf7651b95ed",
                                    "title": "Single - Allianz Premium 2024 (Employee Only) - 142 USD/mo"
                                },
                                {
                                    "const": "6536e182-acfb-4c58-b1b2-b0e4ace371d5",
                                    "title": "Single - Allianz Standard 2024 (Employee Only) - 113 USD/mo"
                                },
                                {
                                    "const": "none",
                                    "title": "I don't want to offer this benefit"
                                }
                            ],
                            "title": "Health Insurance",
                            "type": "string",
                            "x-jsf-presentation": {
                                "inputType": "select"
                            }
                        }
                    },
                    "required": [
                        "benefit-acfe1bee-f7b0-4462-b039-ff2b09d82c30",
                        "benefit-d4446a62-e587-4c66-bc1e-63df4d6bb053",
                        "benefit-2b85e1f9-f22b-47e6-9f90-65c0096d405b"
                    ],
                    "title": "Benefits",
                    "type": "object",
                    "x-jsf-order": [
                        "benefit-acfe1bee-f7b0-4462-b039-ff2b09d82c30",
                        "benefit-d4446a62-e587-4c66-bc1e-63df4d6bb053",
                        "benefit-2b85e1f9-f22b-47e6-9f90-65c0096d405b"
                    ],
                    "x-jsf-presentation": {
                        "inputType": "fieldset"
                    }
                }
            },
            "required": [],
            "type": "object",
            "x-jsf-order": [
                "benefits"
            ]
        }
    }
}
```

## Cost Estimation