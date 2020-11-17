# Backend Routes

## HTML
  * GET / StaticPagesController#root

## API Endpoints
  ### `users`
   * GET /api/users - returns the user information 
   * POST /api/users - sign up
  ### `session`
   * POST /api/session - log in
   * DELETE /api/session - log out

  ### `Board`
   * GET /api/user/boards - returns relevant boards
   * GET /api/user/boards/:id - returns board
   * POST /api/user/boards - creates a board
   * PATCH /api/user/boards/:id - edit a board
   * DELETE /api/user/boards/:id - remove a board

  ### `Pin`
   * GET /api/pins - returns relevant pins
   * GET /api/pins/:id - returns pin
   * POST /api/pins - creates a pin
   * PATCH /api/pins/:id - edit a pin
   * DELETE /api/pins/:id - remove a pin

  ### `follows`
   * POST /api/pins/:author_id/follows - follow an author
   * DELETE /api/pins/:author_id/follows - unlike an author