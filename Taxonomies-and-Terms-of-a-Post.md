Code excerpt below creates a post that belongs to two categories:

    // Find the taxonomy named "category"
    final Taxonomy c =
        WP.getTaxonomies().stream().filter(p -> p.getName().equals("category")).findFirst().get();
    // Create terms in taxonomy if they don't exist
    final Term term1 = X.findOrCreateTerm(c.getName(), "a term");
    final Term term2 = X.findOrCreateTerm(c.getName(), "another term");
    // Create a new post having both terms
    final Post newPost = new Post();
    newPost.setTerms(Arrays.asList(term1, term2));
    newPost.setPost_content("test post");
    newPost.setPost_title("Post title");
    newPost.setPost_excerpt("the excerpt");
    final Integer postid = X.WP.newPost(newPost);
    final Post createdPost = X.WP.getPost(postid);
    // Print out the terms in the created post, they refer to taxonomies
    createdPost.getTerms().stream().forEach(System.out::println);

And here is findorCreateTerm(String,String):

    private static Term findOrCreateTerm(final String taxonomyName, final String name) throws InsufficientRightsException, InvalidArgumentsException, XmlRpcFault {
      return WP.getTerms(taxonomyName).stream().filter(p -> p.getName().equals(name)).findFirst()
        .orElseGet(() -> {
          final Term t = new Term();
          t.setTaxonomy(taxonomyName);
          t.setName(name);
          try {
            final Integer p = X.WP.newTerm(t);
            return WP.getTerm(taxonomyName, p);
          } catch (InsufficientRightsException | InvalidArgumentsException | XmlRpcFault | ObjectNotFoundException e) {
            e.printStackTrace();
          }
          return null;
        });
    }

