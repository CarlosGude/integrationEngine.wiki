# Testing

Testing and quality documentation is maintained in the repository:

- [Testing guide](https://github.com/CarlosGude/integrationEngine/blob/main/docs/testing.md)
- [Quality gates](https://github.com/CarlosGude/integrationEngine/blob/main/docs/advanced/quality.md)
- [Quality audit](https://github.com/CarlosGude/integrationEngine/blob/main/docs/quality-audit.md)

## Main commands

```bash
make test
make stan
make deptrac
make cs
make mutation
make qa
make ci
```

CI covers supported PHP/Symfony stable combinations, style, PHPStan, Deptrac, generator smoke tests, landing checks and Infection. Exact thresholds and measured results belong in the linked quality documents rather than this Wiki page.
