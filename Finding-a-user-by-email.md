```java
Optional<SlackUser> findMe() {
  /**
   * Since we may have to enumerate a large set,
   * we chunk it up into pages, and handle each page separately.
   */
  Iterable<CompletableFuture<Result<List<SlackUser>, SlackError>>> userPageFutures = slackClient.listUsers();

  /**
   * We'll enumerate the pages so we can short-circuit
   * and break out early if we can
   */
  for (CompletableFuture<Result<List<SlackUser>, SlackError>> userPageFuture : userPageFutures) {
    Result<List<SlackUser>, SlackError> pageResult = userPageFuture.join();

    // If there was a problem fetching the page, it'll percolate here as a RTE
    List<SlackUser> slackUsers = pageResult.unwrapOrElseThrow();
    Optional<SlackUser> matchingUser = slackUsers.stream()
        .filter(user ->
            user.getProfile()
                // flatMap just says the profile could be absent, or the email could be absent
                .flatMap(UserProfile::getEmail)
                // keep it only if it's the email we want...
                .filter("eszabowexler@hubspot.com"::equalsIgnoreCase)
                // and we'll filter the original SlackUser list to find the one with the profile that's me!
                .isPresent())
        .findFirst();

    if (matchingUser.isPresent()) {
      return matchingUser;
    }
  }

  return Optional.empty();
}
```