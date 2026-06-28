[Ikea Product Search Autocomplete](https://apify.com/pintostudio/ikea-product-search-Autocomplete?fpr=data)

# 🧠 IKEA Autocomplete Search Actor

This Apify Actor allows you to fetch **autocomplete search suggestions** from IKEA's website, returning related **products**, **pages**, **categories**, and **search suggestions** based on a user query and locale.

---

## 📥 Input

Provide a JSON object as input with the following fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | Yes | The search term to autocomplete |
| `localeCode` | string | Yes | Locale code for language and region (default: `"en_US"`). See full list below. |

**Example input:**

```
{
  "query": "computer",
  "localeCode": "en_GB"
}
```

---

## 📤 Output

The actor returns a structured JSON object containing:

- `searchSuggestions`: Text suggestions related to the query
- `categories`: Matching product categories
- `pages`: Related content or landing pages
- `products`: Related product listings

**Example output:**

```
{
  "searchSuggestions": [
    {
      "text": "computer desk",
      "type": "suggestion"
    }
  ],
  "categories": [
    {
      "id": "123",
      "name": "Desks & Tables",
      "url": "/desks-tables",
      "image": "https://example.com/img.jpg"
    }
  ],
  "pages": [],
  "products": []
}
```

---

## 🌐 Supported `localeCode`s

Some examples of supported locale codes:

- `en_US` — English (United States)
- `fr_FR` — French (France)
- `de_DE` — German (Germany)
- `ja_JP` — Japanese (Japan)
- `es_ES` — Spanish (Spain)

---

## 💡 Use Cases

- **Ecommerce tools** — Show live autocomplete suggestions
- **Market research** — Analyze trending IKEA search terms
- **Localization testing** — Fetch suggestions per language/region
- **Product discovery** — Collect product-related search insights

---

## 🛠 Developer Notes

- Make sure `localeCode` is correctly formatted (e.g., `en_US` not `en-us`).

---

## 📚 Full List of `localeCode`s

 

---

## 🧪 Test the Actor

You can test this Actor on the Apify platform:

- Go to the Actor page.
- Click **"Run"**.
- Enter input JSON like:

```
{
  "query": "sofa",
  "localeCode": "en_GB"
}
```

---

## Related Actor

- [Ikea Product Search](https://apify.com/pintostudio/ikea-product-search)

---

## Support

If you have any questions or encounter any issues, please consult the [Apify documentation](https://docs.apify.com/) or reach out to us through one of the following channels:

- **Telegram**: [@pintoflow](https://t.me/pintoflow)
- **Email**: [pintoflowpt@gmail.com](mailto:pintoflowpt@gmail.com)
- **Apify Platform**: You can also contact us directly through this platform.

---