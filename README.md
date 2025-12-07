EventBooker
🚀 Установка и запуск
 
 Запустите проект:

    1) make dockerRun - ВСЕ УСТАНОВИТСЯ

🧪 Тестирование

Чтобы затестировать код и узнать покрытие введите команду:

    make testAll

💻 Технический стек

    Язык программирования: Go 1.25
    Web-фреймворк: Ginext
    База данных: PostgreSQL
    Миграции: Migrate
    Логгирование: zerolog
    Документация API: Swagger
    Кэш: Redis 
    Контейнеризация: Docker, Docker Compose

HTTP API

r.LoadHTMLGlob("templates/*")
	r.GET("/login", rend.Loginpage)
	r.GET("/register", rend.Registerpage)

	r.POST("/user/register", auth.Register)
	r.POST("/user/login", auth.Login)
	r.POST("/user/refresh", auth.RefreshToken)

	// Группа API с JWT Middleware
	api := r.Group("/api")
	api.Use(jwt.ValidateTokenMiddleware(tokenManager))
	// Применение RequireRole для ролей в API-группе
	api.POST("/events", jwt.RequireRole(RoleAdmin), h.Create)
	api.GET("/events/:id", jwt.RequireRole(RoleUser, RoleAdmin), h.Get)

	// booking — бронирование и управление для авторизованных пользователей
	api.POST("/events/:id/book", jwt.RequireRole(RoleUser, RoleAdmin), h.BookSeat)
	api.POST("/bookings/:booking_id/confirm", jwt.RequireRole(RoleUser, RoleAdmin), h.Confirm)
	api.POST("/bookings/:booking_id/cancel", jwt.RequireRole(RoleUser, RoleAdmin), h.Cancel)
	// HTML роуты (отдача страниц) — тоже с авторизацией, можно так:
	r.Use(jwt.ValidateTokenMiddleware(tokenManager))
	r.GET("/events/:id/bookings", jwt.RequireRole(RoleAdmin), h.ShowBookingList) // список броней — только адми
	r.GET("/events/:id/book", jwt.RequireRole(RoleUser, RoleAdmin), h.ShowBookingForm)
	r.GET("/events", jwt.RequireRole(RoleUser, RoleAdmin), h.ShowEventList)
	r.GET("/events/new", jwt.RequireRole(RoleAdmin), h.ShowEvent)
	r.GET("/events/:id/view", jwt.RequireRole(RoleUser, RoleAdmin), h.ShowEventDetail)
	r.GET("/profile", h.ShowProfile)
	r.POST("/profile", h.UpdateProfile)







