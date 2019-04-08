### Ideas for sat checks

- [ ] Geen toString in error messages (or any place when not needed)
- [ ] Geen log to error
- [ ] Geen catch Exception als Exception niet gethrowed wordt.
- [ ] Geen concatenation in log messages
- [ ] Log ook exceptie variable
- [ ] Logger final, fields die final kunnen zijn final maken.
- [ ] field sort order
- [ ] Maak fields final
- [ ] Add annotation @NonNullByDefault default bij classen extends handler
- [ ] Gebruik van `StandardCharsets.UTF_8.name()` ipv string `UTF8`
- [ ] Method throws exceptie maar die wordt niet gethrowed. 
- [ ] Try with close voor streams.
- [ ] Gebruik interface ipv class (List ipv ArrayList)
- [ ] Gebruik java8 lambda voor functies
- [ ] Nog andere java8 notatie optimalisaties
- [ ] Check of binding aanwezig is in: CODEOWNERS, bom and feature file
- [ ] Check if all words in label start with uppercase character

### Automatically report sat issues to pr

https://github.com/tomasbjerre/violation-comments-to-github-maven-plugin