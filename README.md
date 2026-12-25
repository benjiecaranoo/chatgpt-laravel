# ChatGPT Laravel Integration

A Laravel application integrated with OpenAI's ChatGPT API, enabling AI-powered conversational features within a PHP backend.

## Features
- ChatGPT API integration via the OpenAI PHP client
- Laravel framework structure
- Ready-to-use AI conversation endpoints

## Requirements
- PHP 8.1+
- Composer
- OpenAI API key

## Installation
```bash
composer install
cp .env.example .env
php artisan key:generate
```

Add your OpenAI API key to `.env`:
```
OPENAI_API_KEY=sk-your-key-here
```

Then run:
```bash
php artisan serve
```

## License
MIT