# PulseSurvey - Documentación Técnica

## 4. Mapa de rutas Frontend

Continuamos con el cuarto documento: **Mapa de rutas Frontend**

Este documento define la estructura completa de rutas del frontend de PulseSurvey, organizado como una Single Page Application (SPA) con React Router, incluyendo rutas públicas, privadas, protegidas por roles y navegación completa.

## Arquitectura del Frontend

- **Framework**: React 18+ con TypeScript
- **Routing**: React Router v6
- **State Management**: Redux Toolkit + RTK Query
- **UI Framework**: Material-UI (MUI) v5
- **Autenticación**: JWT con localStorage/sessionStorage
- **Base URL**: `https://app.pulsesurvey.com`

---

## 1. Rutas Públicas (No requieren autenticación)

### 1.1 Landing y Marketing

| Ruta | Componente | Descripción | Layout | SEO |
|------|------------|-------------|---------|-----|
| `/` | `HomePage` | Página principal de marketing | `PublicLayout` | ✅ |
| `/features` | `FeaturesPage` | Características del producto | `PublicLayout` | ✅ |
| `/pricing` | `PricingPage` | Planes y precios | `PublicLayout` | ✅ |
| `/about` | `AboutPage` | Acerca de nosotros | `PublicLayout` | ✅ |
| `/contact` | `ContactPage` | Contacto y soporte | `PublicLayout` | ✅ |
| `/privacy` | `PrivacyPage` | Política de privacidad | `PublicLayout` | ✅ |
| `/terms` | `TermsPage` | Términos de servicio | `PublicLayout` | ✅ |
| `/help` | `HelpCenterPage` | Centro de ayuda | `PublicLayout` | ✅ |

#### Detalles de rutas de marketing:

**Ruta `/`** - HomePage
```tsx
// Componente principal de landing
const HomePage = () => {
  return (
    <PublicLayout>
      <HeroSection />
      <FeaturesSection />
      <TestimonialsSection />
      <CTASection />
    </PublicLayout>
  );
};

// Metadata SEO
export const homePageMeta = {
  title: "PulseSurvey - Encuestas en Tiempo Real",
  description: "Crea, comparte y analiza encuestas interactivas con resultados en tiempo real",
  keywords: "encuestas, surveys, tiempo real, analytics"
};
```

### 1.2 Autenticación

| Ruta | Componente | Descripción | Layout | Redirect |
|------|------------|-------------|---------|----------|
| `/login` | `LoginPage` | Inicio de sesión | `AuthLayout` | `/dashboard` |
| `/register` | `RegisterPage` | Registro de usuario | `AuthLayout` | `/dashboard` |
| `/forgot-password` | `ForgotPasswordPage` | Recuperar contraseña | `AuthLayout` | `/login` |
| `/reset-password/:token` | `ResetPasswordPage` | Confirmar nueva contraseña | `AuthLayout` | `/login` |
| `/verify-email/:token` | `VerifyEmailPage` | Verificar email | `AuthLayout` | `/dashboard` |

#### Detalles de rutas de autenticación:

**Ruta `/login`** - LoginPage
```tsx
const LoginPage = () => {
  const navigate = useNavigate();
  const { login } = useAuth();
  
  const handleLogin = async (credentials) => {
    try {
      await login(credentials);
      navigate('/dashboard');
    } catch (error) {
      // Handle error
    }
  };

  return (
    <AuthLayout title="Iniciar Sesión">
      <LoginForm onSubmit={handleLogin} />
      <SocialLoginButtons />
      <AuthFooter />
    </AuthLayout>
  );
};
```

### 1.3 Participación en Encuestas

| Ruta | Componente | Descripción | Layout | Auth |
|------|------------|-------------|---------|------|
| `/s/:code` | `SurveyParticipationPage` | Responder encuesta por código | `SurveyLayout` | Opcional |
| `/s/:code/preview` | `SurveyPreviewPage` | Vista previa de encuesta | `SurveyLayout` | No |
| `/s/:code/results` | `SurveyResultsPage` | Resultados públicos | `SurveyLayout` | No |
| `/s/:code/thank-you` | `ThankYouPage` | Página de agradecimiento | `SurveyLayout` | No |
| `/invitation/:token` | `InvitationPage` | Aceptar invitación | `SurveyLayout` | No |

#### Detalles de rutas de participación:

**Ruta `/s/:code`** - SurveyParticipationPage
```tsx
const SurveyParticipationPage = () => {
  const { code } = useParams();
  const { data: survey, isLoading } = useGetSurveyByCodeQuery(code);
  const [currentSection, setCurrentSection] = useState(0);
  const [responses, setResponses] = useState({});

  if (isLoading) return <SurveyLoadingSpinner />;
  if (!survey) return <SurveyNotFound />;

  return (
    <SurveyLayout survey={survey}>
      <SurveyHeader survey={survey} />
      <ProgressBar 
        current={currentSection} 
        total={survey.sections.length} 
      />
      <SurveySection 
        section={survey.sections[currentSection]}
        responses={responses}
        onAnswer={handleAnswer}
      />
      <NavigationControls 
        onNext={handleNext}
        onPrevious={handlePrevious}
        onComplete={handleComplete}
      />
    </SurveyLayout>
  );
};
```

---

## 2. Rutas Privadas (Requieren autenticación)

### 2.1 Dashboard Principal

| Ruta | Componente | Descripción | Layout | Roles |
|------|------------|-------------|---------|-------|
| `/dashboard` | `DashboardPage` | Panel principal del usuario | `AppLayout` | Todos |
| `/profile` | `ProfilePage` | Perfil del usuario | `AppLayout` | Todos |
| `/settings` | `SettingsPage` | Configuraciones de cuenta | `AppLayout` | Todos |
| `/notifications` | `NotificationsPage` | Centro de notificaciones | `AppLayout` | Todos |

#### Detalles del dashboard:

**Ruta `/dashboard`** - DashboardPage
```tsx
const DashboardPage = () => {
  const { user } = useAuth();
  const { data: surveys } = useGetUserSurveysQuery();
  const { data: stats } = useGetUserStatsQuery();

  return (
    <AppLayout>
      <DashboardHeader user={user} />
      <StatsCards stats={stats} />
      <RecentSurveys surveys={surveys?.slice(0, 5)} />
      <QuickActions />
      <ActivityFeed />
    </AppLayout>
  );
};

// Protección de ruta
<Route 
  path="/dashboard" 
  element={
    <ProtectedRoute>
      <DashboardPage />
    </ProtectedRoute>
  } 
/>
```

### 2.2 Gestión de Encuestas

| Ruta | Componente | Descripción | Layout | Roles |
|------|------------|-------------|---------|-------|
| `/surveys` | `SurveysListPage` | Lista de encuestas del usuario | `AppLayout` | Creator, Admin |
| `/surveys/new` | `CreateSurveyPage` | Crear nueva encuesta | `AppLayout` | Creator, Admin |
| `/surveys/:id` | `SurveyDetailPage` | Detalle de encuesta | `AppLayout` | Creator, Admin |
| `/surveys/:id/edit` | `EditSurveyPage` | Editar encuesta | `AppLayout` | Creator, Admin |
| `/surveys/:id/builder` | `SurveyBuilderPage` | Constructor de encuesta | `AppLayout` | Creator, Admin |
| `/surveys/:id/preview` | `SurveyPreviewPage` | Vista previa privada | `AppLayout` | Creator, Admin |
| `/surveys/:id/settings` | `SurveySettingsPage` | Configuraciones avanzadas | `AppLayout` | Creator, Admin |

#### Detalles de gestión de encuestas:

**Ruta `/surveys/new`** - CreateSurveyPage
```tsx
const CreateSurveyPage = () => {
  const navigate = useNavigate();
  const [createSurvey] = useCreateSurveyMutation();

  const handleCreate = async (surveyData) => {
    try {
      const result = await createSurvey(surveyData).unwrap();
      navigate(`/surveys/${result.id}/builder`);
    } catch (error) {
      toast.error('Error al crear la encuesta');
    }
  };

  return (
    <AppLayout>
      <PageHeader 
        title="Nueva Encuesta" 
        subtitle="Crea una encuesta desde cero"
      />
      <CreateSurveyWizard onComplete={handleCreate} />
    </AppLayout>
  );
};
```

**Ruta `/surveys/:id/builder`** - SurveyBuilderPage
```tsx
const SurveyBuilderPage = () => {
  const { id } = useParams();
  const { data: survey } = useGetSurveyQuery(id);
  const [selectedSection, setSelectedSection] = useState(0);
  const [selectedQuestion, setSelectedQuestion] = useState(null);

  return (
    <AppLayout sidebar={false}>
      <BuilderHeader survey={survey} />
      <div className="builder-container">
        <SectionsList 
          sections={survey?.sections}
          selected={selectedSection}
          onSelect={setSelectedSection}
        />
        <QuestionEditor 
          question={selectedQuestion}
          onSave={handleSaveQuestion}
        />
        <PropertiesPanel 
          survey={survey}
          question={selectedQuestion}
        />
      </div>
    </AppLayout>
  );
};
```

### 2.3 Análisis y Resultados

| Ruta | Componente | Descripción | Layout | Roles |
|------|------------|-------------|---------|-------|
| `/surveys/:id/analytics` | `SurveyAnalyticsPage` | Análisis completo de encuesta | `AppLayout` | Creator, Admin |
| `/surveys/:id/responses` | `ResponsesListPage` | Lista de respuestas | `AppLayout` | Creator, Admin |
| `/surveys/:id/responses/:responseId` | `ResponseDetailPage` | Detalle de respuesta individual | `AppLayout` | Creator, Admin |
| `/surveys/:id/reports` | `ReportsPage` | Reportes avanzados | `AppLayout` | Creator, Admin |
| `/surveys/:id/exports` | `ExportsPage` | Gestión de exportaciones | `AppLayout` | Creator, Admin |

#### Detalles de análisis:

**Ruta `/surveys/:id/analytics`** - SurveyAnalyticsPage
```tsx
const SurveyAnalyticsPage = () => {
  const { id } = useParams();
  const { data: analytics } = useGetSurveyAnalyticsQuery(id);
  const { data: survey } = useGetSurveyQuery(id);
  const [dateRange, setDateRange] = useState({ 
    from: subDays(new Date(), 30), 
    to: new Date() 
  });

  return (
    <AppLayout>
      <AnalyticsHeader 
        survey={survey} 
        dateRange={dateRange}
        onDateRangeChange={setDateRange}
      />
      <AnalyticsGrid>
        <MetricsCards analytics={analytics} />
        <ResponsesChart data={analytics?.responsesByDay} />
        <CompletionRateChart data={analytics?.completionTrend} />
        <QuestionAnalytics questions={survey?.questions} />
        <DemographicsChart data={analytics?.demographics} />
      </AnalyticsGrid>
    </AppLayout>
  );
};
```

### 2.4 Colaboración y Compartir

| Ruta | Componente | Descripción | Layout | Roles |
|------|------------|-------------|---------|-------|
| `/surveys/:id/share` | `ShareSurveyPage` | Opciones para compartir | `AppLayout` | Creator, Admin |
| `/surveys/:id/invitations` | `InvitationsPage` | Gestión de invitaciones | `AppLayout` | Creator, Admin |
| `/surveys/:id/embed` | `EmbedOptionsPage` | Opciones de embebido | `AppLayout` | Creator, Admin |
| `/surveys/:id/qr-code` | `QRCodePage` | Generador de código QR | `AppLayout` | Creator, Admin |

---

## 3. Rutas de Administración (Solo Admin)

### 3.1 Panel de Administración

| Ruta | Componente | Descripción | Layout | Permisos |
|------|------------|-------------|---------|----------|
| `/admin` | `AdminDashboardPage` | Dashboard de administración | `AdminLayout` | Admin |
| `/admin/users` | `UsersManagementPage` | Gestión de usuarios | `AdminLayout` | Admin |
| `/admin/surveys` | `SurveysManagementPage` | Gestión global de encuestas | `AdminLayout` | Admin |
| `/admin/analytics` | `GlobalAnalyticsPage` | Estadísticas globales | `AdminLayout` | Admin |
| `/admin/system` | `SystemSettingsPage` | Configuraciones del sistema | `AdminLayout` | Admin |

#### Detalles de administración:

**Ruta `/admin/users`** - UsersManagementPage
```tsx
const UsersManagementPage = () => {
  const [filters, setFilters] = useState({
    role: 'all',
    status: 'all',
    search: ''
  });
  const { data: users, isLoading } = useGetAllUsersQuery(filters);

  return (
    <AdminLayout>
      <PageHeader title="Gestión de Usuarios" />
      <UsersFilters filters={filters} onChange={setFilters} />
      <UsersTable 
        users={users} 
        loading={isLoading}
        onEdit={handleEditUser}
        onDeactivate={handleDeactivateUser}
        onDelete={handleDeleteUser}
      />
      <UserModal 
        open={modalOpen}
        user={selectedUser}
        onClose={handleCloseModal}
        onSave={handleSaveUser}
      />
    </AdminLayout>
  );
};

// Protección de ruta admin
<Route 
  path="/admin/*" 
  element={
    <AdminRoute>
      <AdminRoutes />
    </AdminRoute>
  } 
/>
```

### 3.2 Logs y Auditoría

| Ruta | Componente | Descripción | Layout | Permisos |
|------|------------|-------------|---------|----------|
| `/admin/audit` | `AuditLogsPage` | Logs de auditoría | `AdminLayout` | Admin |
| `/admin/security` | `SecurityPage` | Eventos de seguridad | `AdminLayout` | Admin |
| `/admin/monitoring` | `MonitoringPage` | Monitoreo del sistema | `AdminLayout` | Admin |

---

## 4. Rutas de Error y Especiales

### 4.1 Páginas de Error

| Ruta | Componente | Descripción | Layout | Público |
|------|------------|-------------|---------|---------|
| `/404` | `NotFoundPage` | Página no encontrada | `ErrorLayout` | ✅ |
| `/403` | `ForbiddenPage` | Acceso denegado | `ErrorLayout` | ✅ |
| `/500` | `ServerErrorPage` | Error del servidor | `ErrorLayout` | ✅ |
| `/maintenance` | `MaintenancePage` | Modo mantenimiento | `ErrorLayout` | ✅ |
| `/offline` | `OfflinePage` | Sin conexión | `ErrorLayout` | ✅ |

### 4.2 Rutas de Utilidad

| Ruta | Componente | Descripción | Layout | Auth |
|------|------------|-------------|---------|------|
| `/loading` | `LoadingPage` | Página de carga | `MinimalLayout` | No |
| `/redirect` | `RedirectHandler` | Manejador de redirecciones | - | No |
| `/callback/:provider` | `OAuthCallback` | Callback de OAuth | `MinimalLayout` | No |

---

## 5. Estructura de Layouts

### 5.1 Layout Público
```tsx
const PublicLayout = ({ children }) => {
  return (
    <div className="public-layout">
      <PublicHeader />
      <main className="main-content">
        {children}
      </main>
      <PublicFooter />
    </div>
  );
};
```

### 5.2 Layout de Autenticación
```tsx
const AuthLayout = ({ children, title }) => {
  return (
    <div className="auth-layout">
      <div className="auth-container">
        <AuthHeader title={title} />
        <div className="auth-content">
          {children}
        </div>
      </div>
      <AuthBackground />
    </div>
  );
};
```

### 5.3 Layout de Aplicación
```tsx
const AppLayout = ({ children, sidebar = true }) => {
  const { user } = useAuth();
  
  return (
    <div className="app-layout">
      <AppHeader user={user} />
      <div className="app-body">
        {sidebar && <Sidebar />}
        <main className="app-main">
          {children}
        </main>
      </div>
    </div>
  );
};
```

### 5.4 Layout de Encuesta
```tsx
const SurveyLayout = ({ children, survey }) => {
  return (
    <div className="survey-layout">
      <SurveyHeader survey={survey} />
      <div className="survey-content">
        {children}
      </div>
      <SurveyFooter />
    </div>
  );
};
```

---

## 6. Configuración de Router

### 6.1 Router Principal
```tsx
const AppRouter = () => {
  return (
    <BrowserRouter>
      <Routes>
        {/* Rutas públicas */}
        <Route path="/" element={<HomePage />} />
        <Route path="/features" element={<FeaturesPage />} />
        <Route path="/login" element={<LoginPage />} />
        <Route path="/register" element={<RegisterPage />} />
        
        {/* Rutas de encuestas públicas */}
        <Route path="/s/:code" element={<SurveyParticipationPage />} />
        <Route path="/s/:code/preview" element={<SurveyPreviewPage />} />
        
        {/* Rutas privadas */}
        <Route path="/dashboard" element={
          <ProtectedRoute>
            <DashboardPage />
          </ProtectedRoute>
        } />
        
        {/* Rutas de encuestas privadas */}
        <Route path="/surveys/*" element={
          <ProtectedRoute roles={['creator', 'admin']}>
            <SurveyRoutes />
          </ProtectedRoute>
        } />
        
        {/* Rutas de administración */}
        <Route path="/admin/*" element={
          <AdminRoute>
            <AdminRoutes />
          </AdminRoute>
        } />
        
        {/* Rutas de error */}
        <Route path="/404" element={<NotFoundPage />} />
        <Route path="*" element={<Navigate to="/404" replace />} />
      </Routes>
    </BrowserRouter>
  );
};
```

### 6.2 Componentes de Protección
```tsx
const ProtectedRoute = ({ children, roles = [] }) => {
  const { user, isAuthenticated } = useAuth();
  const location = useLocation();

  if (!isAuthenticated) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  if (roles.length > 0 && !roles.includes(user.role)) {
    return <Navigate to="/403" replace />;
  }

  return children;
};

const AdminRoute = ({ children }) => {
  return (
    <ProtectedRoute roles={['admin']}>
      {children}
    </ProtectedRoute>
  );
};
```

---

## 7. Navegación y Breadcrumbs

### 7.1 Estructura de Navegación
```tsx
const navigationStructure = {
  dashboard: {
    title: 'Dashboard',
    path: '/dashboard',
    icon: 'dashboard'
  },
  surveys: {
    title: 'Encuestas',
    path: '/surveys',
    icon: 'survey',
    children: {
      new: { title: 'Nueva', path: '/surveys/new' },
      list: { title: 'Mis Encuestas', path: '/surveys' }
    }
  },
  analytics: {
    title: 'Análisis',
    path: '/analytics',
    icon: 'analytics'
  },
  profile: {
    title: 'Perfil',
    path: '/profile',
    icon: 'person'
  }
};
```

### 7.2 Breadcrumbs Dinámicos
```tsx
const useBreadcrumbs = () => {
  const location = useLocation();
  const params = useParams();

  return useMemo(() => {
    const pathSegments = location.pathname.split('/').filter(Boolean);
    return generateBreadcrumbs(pathSegments, params);
  }, [location.pathname, params]);
};
```

---

## 8. Gestión de Estado de Rutas

### 8.1 Query Parameters
```tsx
// Filtros en listas
const useQueryFilters = (defaultFilters = {}) => {
  const [searchParams, setSearchParams] = useSearchParams();
  
  const filters = useMemo(() => ({
    ...defaultFilters,
    ...Object.fromEntries(searchParams.entries())
  }), [searchParams, defaultFilters]);

  const updateFilters = (newFilters) => {
    setSearchParams(new URLSearchParams(newFilters));
  };

  return [filters, updateFilters];
};
```

### 8.2 Persistencia de Estado
```tsx
// Guardar progreso en localStorage
const useSurveyProgress = (surveyId) => {
  const [progress, setProgress] = useState(() => {
    const saved = localStorage.getItem(`survey_progress_${surveyId}`);
    return saved ? JSON.parse(saved) : {};
  });

  useEffect(() => {
    localStorage.setItem(`survey_progress_${surveyId}`, JSON.stringify(progress));
  }, [progress, surveyId]);

  return [progress, setProgress];
};
```

---

## 9. Lazy Loading y Code Splitting

### 9.1 Carga Perezosa de Componentes
```tsx
// Lazy loading de páginas pesadas
const SurveyBuilderPage = lazy(() => import('../pages/SurveyBuilderPage'));
const AnalyticsPage = lazy(() => import('../pages/AnalyticsPage'));
const AdminDashboard = lazy(() => import('../pages/admin/AdminDashboard'));

// Wrapper con Suspense
const LazyRoute = ({ children }) => (
  <Suspense fallback={<PageLoadingSpinner />}>
    {children}
  </Suspense>
);
```

### 9.2 Preloading de Rutas
```tsx
// Precargar rutas críticas
const preloadCriticalRoutes = () => {
  import('../pages/DashboardPage');
  import('../pages/SurveysListPage');
};

// Precargar en hover
const PreloadLink = ({ to, children, ...props }) => {
  const handleMouseEnter = () => {
    router.preloadRoute(to);
  };

  return (
    <Link to={to} onMouseEnter={handleMouseEnter} {...props}>
      {children}
    </Link>
  );
};
```

---

## 10. SEO y Meta Tags

### 10.1 Meta Tags Dinámicos
```tsx
const usePageMeta = (meta) => {
  useEffect(() => {
    document.title = meta.title || 'PulseSurvey';
    
    // Meta description
    const metaDescription = document.querySelector('meta[name="description"]');
    if (metaDescription) {
      metaDescription.setAttribute('content', meta.description || '');
    }

    // Open Graph tags
    const ogTitle = document.querySelector('meta[property="og:title"]');
    if (ogTitle) {
      ogTitle.setAttribute('content', meta.title || '');
    }
  }, [meta]);
};
```

### 10.2 Sitemap Dinámico
```tsx
// Generación de sitemap para rutas públicas
const publicRoutes = [
  { path: '/', priority: 1.0, changefreq: 'daily' },
  { path: '/features', priority: 0.8, changefreq: 'weekly' },
  { path: '/pricing', priority: 0.8, changefreq: 'weekly' },
  { path: '/help', priority: 0.6, changefreq: 'monthly' }
];
```