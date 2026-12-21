# Corporate Website CMS

Laravel and Filament content management system for a corporate research website with blogs, projects, workshops, researchers, and sponsors.

## Quick Start

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
# Configure your MySQL database in .env
php artisan migrate --seed
php artisan make:filament-user
npm run build
php artisan serve
```

Sign in to the admin panel at `http://127.0.0.1:8000/admin`.

## Features

- **Filament admin panel** - Manage blogs, projects, workshops, researchers, collaborators, sponsors, and the contact inbox from one dashboard.
- **Public site pages** - Livewire pages for home, about, blog, projects, workshops, researchers, collaborators, sponsors, and contact.
- **Contact inbox** - Stores contact form submissions in the admin panel and sends notification email.

## Communication

[GitHub Discussions](https://github.com/fathulfahmy/corporate-website-cms/discussions) and [LinkedIn](https://www.linkedin.com/in/fathulfahmy) are available.

## Contributing

Contributions Welcome! You can contribute in the following ways.

- Create an Issue - [Propose a new feature](https://github.com/fathulfahmy/corporate-website-cms/issues/new?template=feature-request.yml). [Report a bug](https://github.com/fathulfahmy/corporate-website-cms/issues/new?template=bug-report.yml).
- Share - Share your thoughts on blog, social media, and others.
- Sponsor - Support the maintainers through GitHub Sponsors: [@fathulfahmy](https://github.com/sponsors/fathulfahmy).

For more details, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributors

Thanks to [all contributors](https://github.com/fathulfahmy/corporate-website-cms/graphs/contributors)!

## Authors

[Fathul Fahmy](https://github.com/fathulfahmy)

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.
