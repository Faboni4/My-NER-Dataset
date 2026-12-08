# Annotation Guidelines
Guideline G3: Named entity recognition
Labels: PERSON, ORG, LOC, DATE.
Label the shortest span that is the full name. Exclude titles (Dr., Mr., President) from PERSON.
ORG: companies, institutions, agencies. Not generic words like “the company.”
LOC: countries, cities, rivers, lakes, parks, buildings and landmarks. Label the full name, such as “Lake Kivu.” Do not label nationality words (“Rwandan”).
DATE: specific dates, days, months, years, date ranges (as one span), and relative dates such as “yesterday” and “next Friday.” Do not label vague words such as “recently.”
If a name contains another entity (“University of Rwanda”), label only the outer name.
Exclude possessive ’s and leading “the.”
Label every mention. Do not label pronouns or products.
When a name could be two types (for example Amazon), use the context.
