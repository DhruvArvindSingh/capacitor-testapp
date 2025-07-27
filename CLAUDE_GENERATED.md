# Claude Generated Code

**Task**: Objective: Help design and implement new features based on the current roadmap or project needs. Focus on clean, scalable, and testable code  Claude Tasks:  🧩 Feature Implementation Read the existing codebase and integrate new feature modules where appropriate.  Ensure new code follows existing patterns and conventions.  🗂️ Example Features (replace/add specifics as needed): Add user role-based access control  Implement export to PDF  Add multi-language support  Enable dark mode toggle  🧪 Testing & Documentation Add unit/integration tests for new functionality.  Update README or in-code comments if required.

**Generated on**: Sun Jul 27 14:54:39 UTC 2025

## Generated Content

```
I'll help you implement key features for transforming this Capacitor test app into a government billing/invoicing application. Based on the codebase analysis, I'll implement user role-based access control, PDF export functionality, and multi-language support.

## FILES_TO_CREATE

1. `src/types/auth.ts`
2. `src/types/invoice.ts`
3. `src/contexts/AuthContext.tsx`
4. `src/contexts/ThemeContext.tsx`
5. `src/contexts/LanguageContext.tsx`
6. `src/services/authService.ts`
7. `src/services/invoiceService.ts`
8. `src/services/pdfService.ts`
9. `src/hooks/useAuth.ts`
10. `src/hooks/useTheme.ts`
11. `src/hooks/useLanguage.ts`
12. `src/pages/Login.tsx`
13. `src/pages/Dashboard.tsx`
14. `src/pages/Invoices.tsx`
15. `src/pages/CreateInvoice.tsx`
16. `src/pages/Settings.tsx`
17. `src/components/ProtectedRoute.tsx`
18. `src/components/InvoiceList.tsx`
19. `src/components/InvoiceForm.tsx`
20. `src/components/ThemeToggle.tsx`
21. `src/components/LanguageSelector.tsx`
22. `src/locales/en.json`
23. `src/locales/fr.json`
24. `src/locales/es.json`
25. `src/utils/invoice.ts`
26. `src/utils/validation.ts`

## FILES_TO_MODIFY

1. `package.json`
2. `src/App.tsx`
3. `src/routes.tsx`
4. `src/components/Menu.tsx`
5. `src/theme/variables.css`

## CODE_CHANGES

### 1. Update package.json

```json
{
  "name": "government-billing-app",
  "version": "1.0.0",
  "private": true,
  "description": "Government Billing and Invoicing Application",
  "scripts": {
    "build": "tsc && vite build",
    "fmt": "npm run prettier -- --write",
    "lint": "npm run prettier -- --check",
    "prettier": "prettier '{src,scripts,public}/**/*.{css,html,ts,tsx,mjs}'",
    "start": "vite",
    "test": "jest",
    "test:watch": "jest --watch",
    "toggle-local": "node ./scripts/toggle-local.mjs",
    "update-all": "node ./scripts/update-all.mjs"
  },
  "dependencies": {
    "@capacitor/action-sheet": "^7.0.0",
    "@capacitor/android": "^7.0.0",
    "@capacitor/app": "^7.0.0",
    "@capacitor/browser": "^7.0.0",
    "@capacitor/core": "^7.0.1",
    "@capacitor/device": "^7.0.0",
    "@capacitor/filesystem": "^7.0.0",
    "@capacitor/preferences": "^7.0.0",
    "@capacitor/share": "^7.0.0",
    "@capacitor/ios": "^7.0.1",
    "@ionic/react": "^8.0.0",
    "@ionic/react-router": "^8.0.0",
    "@types/react": "^18.0.27",
    "@types/react-dom": "^18.0.10",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router": "^5.3.4",
    "react-router-dom": "^5.3.4",
    "typescript": "^4.9.4",
    "vite": "^4.1.1",
    "jspdf": "^2.5.1",
    "html2canvas": "^1.4.1",
    "date-fns": "^2.30.0",
    "uuid": "^9.0.0",
    "yup": "^1.2.0"
  },
  "devDependencies": {
    "@testing-library/jest-dom": "^5.16.5",
    "@testing-library/react": "^13.4.0",
    "@testing-library/user-event": "^14.4.3",
    "@types/jest": "^29.5.3",
    "@types/uuid": "^9.0.0",
    "@vitejs/plugin-legacy": "^4.0.2",
    "@vitejs/plugin-react": "^3.1.0",
    "jest": "^29.5.0",
    "jest-environment-jsdom": "^29.5.0",
    "prettier": "^2.8.8"
  }
}
```

### 2. Create src/types/auth.ts

```typescript
export interface User {
  id: string;
  email: string;
  firstName: string;
  lastName: string;
  role: UserRole;
  department: string;
  permissions: Permission[];
  createdAt: Date;
  lastLogin?: Date;
}

export enum UserRole {
  ADMIN = 'admin',
  MANAGER = 'manager',
  CLERK = 'clerk',
  VIEWER = 'viewer'
}

export enum Permission {
  CREATE_INVOICE = 'create_invoice',
  EDIT_INVOICE = 'edit_invoice',
  DELETE_INVOICE = 'delete_invoice',
  VIEW_INVOICE = 'view_invoice',
  EXPORT_INVOICE = 'export_invoice',
  MANAGE_USERS = 'manage_users',
  VIEW_REPORTS = 'view_reports',
  SYSTEM_CONFIG = 'system_config'
}

export interface LoginCredentials {
  email: string;
  password: string;
}

export interface AuthState {
  user: User | null;
  isAuthenticated: boolean;
  isLoading: boolean;
  error: string | null;
}
```

### 3. Create src/types/invoice.ts

```typescript
export interface Invoice {
  id: string;
  invoiceNumber: string;
  clientName: string;
  clientEmail: string;
  clientAddress: string;
  issueDate: Date;
  dueDate: Date;
  status: InvoiceStatus;
  items: InvoiceItem[];
  subtotal: number;
  tax: number;
  total: number;
  notes?: string;
  createdBy: string;
  createdAt: Date;
  updatedAt: Date;
}

export interface InvoiceItem {
  id: string;
  description: string;
  quantity: number;
  unitPrice: number;
  total: number;
}

export enum InvoiceStatus {
  DRAFT = 'draft',
  PENDING = 'pending',
  PAID = 'paid',
  OVERDUE = 'overdue',
  CANCELLED = 'cancelled'
}

export interface InvoiceFilters {
  status?: InvoiceStatus;
  dateFrom?: Date;
  dateTo?: Date;
  clientName?: string;
}
```

### 4. Create src/contexts/AuthContext.tsx

```typescript
import React, { createContext, useContext, useReducer, useEffect, ReactNode } from 'react';
import { User, AuthState, LoginCredentials } from '../types/auth';
import { authService } from '../services/authService';

interface AuthContextType extends AuthState {
  login: (credentials: LoginCredentials) => Promise<void>;
  logout: () => Promise<void>;
  checkAuth: () => Promise<void>;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

type AuthAction = 
  | { type: 'AUTH_START' }
  | { type: 'AUTH_SUCCESS'; payload: User }
  | { type: 'AUTH_FAILURE'; payload: string }
  | { type: 'LOGOUT' };

const authReducer = (state: AuthState, action: AuthAction): AuthState => {
  switch (action.type) {
    case 'AUTH_START':
      return { ...state, isLoading: true, error: null };
    case 'AUTH_SUCCESS':
      return {
        ...state,
        user: action.payload,
        isAuthenticated: true,
        isLoading: false,
        error: null
      };
    case 'AUTH_FAILURE':
      return {
        ...state,
        user: null,
        isAuthenticated: false,
        isLoading: false,
        error: action.payload
      };
    case 'LOGOUT':
      return {
        ...state,
        user: null,
        isAuthenticated: false,
        isLoading: false,
        error: null
      };
    default:
      return state;
  }
};

const initialState: AuthState = {
  user: null,
  isAuthenticated: false,
  isLoading: false,
  error: null
};

export const AuthProvider: React.FC<{ children: ReactNode }> = ({ children }) => {
  const [state, dispatch] = useReducer(authReducer, initialState);

  const login = async (credentials: LoginCredentials) => {
    dispatch({ type: 'AUTH_START' });
    try {
      const user = await authService.login(credentials);
      dispatch({ type: 'AUTH_SUCCESS', payload: user });
    } catch (error) {
      dispatch({ type: 'AUTH_FAILURE', payload: error instanceof Error ? error.message : 'Login failed' });
    }
  };

  const logout = async () => {
    try {
      await authService.logout();
      dispatch({ type: 'LOGOUT' });
    } catch (error) {
      console.error('Logout error:', error);
    }
  };

  const checkAuth = async () => {
    dispatch({ type: 'AUTH_START' });
    try {
      const user = await authService.getCurrentUser();
      if (user) {
        dispatch({ type: 'AUTH_SUCCESS', payload: user });
      } else {
        dispatch({ type: 'LOGOUT' });
      }
    } catch (error) {
      dispatch({ type: 'AUTH_FAILURE', payload: 'Authentication check failed' });
    }
  };

  useEffect(() => {
    checkAuth();
  }, []);

  return (
    <AuthContext.Provider value={{ ...state, login, logout, checkAuth }}>
      {children}
    </AuthContext.Provider>
  );
};

export const useAuth = (): AuthContextType => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
};
```

### 5. Create src/contexts/ThemeContext.tsx

```typescript
import React, { createContext, useContext, useState, useEffect, ReactNode } from 'react';
import { Preferences } from '@capacitor/preferences';

interface ThemeContextType {
  isDarkMode: boolean;
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

export const ThemeProvider: React.FC<{ children: ReactNode }> = ({ children }) => {
  const [isDarkMode, setIsDarkMode] = useState(false);

  useEffect(() => {
    const loadTheme = async () => {
      const { value } = await Preferences.get({ key: 'theme' });
      setIsDarkMode(value === 'dark');
    };
    loadTheme();
  }, []);

  useEffect(() => {
    document.body.classList.toggle('dark', isDarkMode);
  }, [isDarkMode]);

  const toggleTheme = async () => {
    const newTheme = !isDarkMode;
    setIsDarkMode(newTheme);
    await Preferences.set({ key: 'theme', value: newTheme ? 'dark' : 'light' });
  };

  return (
    <ThemeContext.Provider value={{ isDarkMode, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};

export const useTheme = (): ThemeContextType => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
};
```

### 6. Create src/contexts/LanguageContext.tsx

```typescript
import React, { createContext, useContext, useState, useEffect, ReactNode } from 'react';
import { Preferences } from '@capacitor/preferences';

interface LanguageContextType {
  language: string;
  translations: Record<string, string>;
  setLanguage: (lang: string) => void;
  t: (key: string, fallback?: string) => string;
}

const LanguageContext = createContext<LanguageContextType | undefined>(undefined);

const loadTranslations = async (lang: string): Promise<Record<string, string>> => {
  try {
    const translations = await import(`../locales/${lang}.json`);
    return translations.default;
  } catch (error) {
    console.error(`Failed to load translations for ${lang}:`, error);
    const fallback = await import('../locales/en.json');
    return fallback.default;
  }
};

export const LanguageProvider: React.FC<{ children: ReactNode }> = ({ children }) => {
  const [language, setLanguageState] = useState('en');
  const [translations, setTranslations] = useState<Record<string, string>>({});

  useEffect(() => {
    const loadLanguage = async () => {
      const { value } = await Preferences.get({ key: 'language' });
      const lang = value || 'en';
      setLanguageState(lang);
      const trans = await loadTranslations(lang);
      setTranslations(trans);
    };
    loadLanguage();
  }, []);

  const setLanguage = async (lang: string) => {
    setLanguageState(lang);
    await Preferences.set({ key: 'language', value: lang });
    const trans = await loadTranslations(lang);
    setTranslations(trans);
  };

  const t = (key: string, fallback?: string): string => {
    return translations[key] || fallback || key;
  };

  return (
    <LanguageContext.Provider value={{ language, translations, setLanguage, t }}>
      {children}
    </LanguageContext.Provider>
  );
};

export const useLanguage = (): LanguageContextType => {
  const context = useContext(LanguageContext);
  if (!context) {
    throw new Error('useLanguage must be used within a LanguageProvider');
  }
  return context;
};
```

### 7. Create src/services/authService.ts

```typescript
import { Preferences } from '@capacitor/preferences';
import { User, LoginCredentials, UserRole, Permission } from '../types/auth';

class AuthService {
  private readonly TOKEN_KEY = 'auth_token';
  private readonly USER_KEY = 'current_user';

  async login(credentials: LoginCredentials): Promise<User> {
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 1000));
    
    // Mock authentication - replace with actual API call
    if (credentials.email === 'admin@gov.com' && credentials.password === 'admin123') {
      const user: User = {
        id: '1',
        email: credentials.email,
        firstName: 'Admin',
        lastName: 'User',
        role: UserRole.ADMIN,
        department: 'Finance',
        permissions: Object.values(Permission),
        createdAt: new Date(),
        lastLogin: new Date()
      };
      
      await Preferences.set({ key: this.TOKEN_KEY, value: 'mock-token' });
      await Preferences.set({ key: this.USER_KEY, value: JSON.stringify(user) });
      
      return user;
    }
    
    throw new Error('Invalid credentials');
  }

  async logout(): Promise<void> {
    await Preferences.remove({ key: this.TOKEN_KEY });
    await Preferences.remove({ key: this.USER_KEY });
  }

  async getCurrentUser(): Promise<User | null> {
    const { value: token } = await Preferences.get({ key: this.TOKEN_KEY });
    const { value: userData } = await Preferences.get({ key: this.USER_KEY });
    
    if (!token || !userData) {
      return null;
    }
    
    try {
      return JSON.parse(userData);
    } catch (error) {
      return null;
    }
  }

  async hasPermission(permission: Permission): Promise<boolean> {
    const user = await this.getCurrentUser();
    return user?.permissions.includes(permission) || false;
  }
}

export const authService = new AuthService();
```

### 8. Create src/services/invoiceService.ts

```typescript
import { Preferences } from '@capacitor/preferences';
import { Invoice, InvoiceStatus, InvoiceFilters } from '../types/invoice';
import { v4 as uuidv4 } from 'uuid';

class InvoiceService {
  private readonly INVOICES_KEY = 'invoices';

  async getInvoices(filters?: InvoiceFilters): Promise<Invoice[]> {
    const { value } = await Preferences.get({ key: this.INVOICES_KEY });
    let invoices: Invoice[] = value ? JSON.parse(value) : [];
    
    // Apply filters
    if (filters) {
      invoices = invoices.filter(invoice => {
        if (filters.status && invoice.status !== filters.status) return false;
        if (filters.clientName && !invoice.clientName.toLowerCase().includes(filters.clientName.toLowerCase())) return false;
        if (filters.dateFrom && new Date(invoice.issueDate) < filters.dateFrom) return false;
        if (filters.dateTo && new Date(invoice.issueDate) > filters.dateTo) return false;
        return true;
      });
    }
    
    return invoices;
  }

  async getInvoice(id: string): Promise<Invoice | null> {
    const invoices = await this.getInvoices();
    return invoices.find(invoice => invoice.id === id) || null;
  }

  async createInvoice(invoice: Omit<Invoice, 'id' | 'createdAt' | 'updatedAt'>): Promise<Invoice> {
    const newInvoice: Invoice = {
      ...invoice,
      id: uuidv4(),
      createdAt: new Date(),
      updatedAt: new Date()
    };
    
    const invoices = await this.getInvoices();
    invoices.push(newInvoice);
    await Preferences.set({ key: this.INVOICES_KEY, value: JSON.stringify(invoices) });
    
    return newInvoice;
  }

  async updateInvoice(id: string, updates: Partial<Invoice>): Promise<Invoice> {
    const invoices = await this.getInvoices();
    const index = invoices.findIndex(invoice => invoice.id === id);
    
    if (index === -1) {
      throw new Error('Invoice not found');
    }
    
    invoices[index] = { ...invoices[index], ...updates, updatedAt: new Date() };
    await Preferences.set({ key: this.INVOICES_KEY, value: JSON.stringify(invoices) });
    
    return invoices[index];
  }

  async deleteInvoice(id: string): Promise<void> {
    const invoices = await this.getInvoices();
    const filteredInvoices = invoices.filter(invoice => invoice.id !== id);
    await Preferences.set({ key: this.INVOICES_KEY, value: JSON.stringify(filteredInvoices) });
  }

  generateInvoiceNumber(): string {
    const now = new Date();
    const year = now.getFullYear();
    const month = String(now.getMonth() + 1).padStart(2, '0');
    const day = String(now.getDate()).padStart(2, '0');
    const random = Math.floor(Math.random() * 1000).toString().padStart(3, '0');
    
    return `INV-${year}${month}${day}-${random}`;
  }
}

export const invoiceService = new InvoiceService();
```

### 9. Create src/services/pdfService.ts

```typescript
import jsPDF from 'jspdf';
import html2canvas from 'html2canvas';
import { Invoice } from '../types/invoice';
import { Share } from '@capacitor/share';
import { Filesystem, Directory, Encoding } from '@capacitor/filesystem';

class PDFService {
  async generateInvoicePDF(invoice: Invoice): Promise<string> {
    const pdf = new jsPDF();
    
    // Header
    pdf.setFontSize(20);
    pdf.text('GOVERNMENT INVOICE', 20, 30);
    
    // Invoice details
    pdf.setFontSize(12);
    pdf.text(`Invoice Number: ${invoice.invoiceNumber}`, 20, 50);
    pdf.text(`Issue Date: ${new Date(invoice.issueDate).toLocaleDateString()}`, 20, 60);
    pdf.text(`Due Date: ${new Date(invoice.dueDate).toLocaleDateString()}`, 20, 70);
    pdf.text(`Status: ${invoice.status.toUpperCase()}`, 20, 80);
    
    // Client information
    pdf.text('Bill To:', 20, 100);
    pdf.text(invoice.clientName, 20, 110);
    pdf.text(invoice.clientEmail, 20, 120);
    pdf.text(invoice.clientAddress, 20, 130);
    
    // Items table
    let yPosition = 160;
    pdf.text('Description', 20, yPosition);
    pdf.text('Qty', 100, yPosition);
    pdf.text('Unit Price', 130, yPosition);
    pdf.text('Total', 170, yPosition);
    
    yPosition += 10;
    invoice.items.forEach(item => {
      pdf.text(item.description, 20, yPosition);
      pdf.text(item.quantity.toString(), 100, yPosition);
      pdf.text(`$${item.unitPrice.toFixed(2)}`, 130, yPosition);
      pdf.text(`$${item.total.toFixed(2)}`, 170, yPosition);
      yPosition += 10;
    });
    
    // Totals
    yPosition += 10;
    pdf.text(`Subtotal: $${invoice.subtotal.toFixed(2)}`, 130, yPosition);
    pdf.text(`Tax: $${invoice.tax.toFixed(2)}`, 130, yPosition + 10);
    pdf.text(`Total: $${invoice.total.toFixed(2)}`, 130, yPosition + 20);
    
    // Notes
    if (invoice.notes) {
      pdf.text('Notes:', 20, yPosition + 40);
      pdf.text(invoice.notes, 20, yPosition + 50);
    }
    
    return pdf.output('datauristring');
  }

  async exportToPDF(invoice: Invoice): Promise<void> {
    try {
      const pdfData = await this.generateInvoicePDF(invoice);
      const fileName = `invoice_${invoice.invoiceNumber}.pdf`;
      
      // Save to device
      await Filesystem.writeFile({
        path: fileName,
        data: pdfData.split(',')[1], // Remove data URL prefix
        directory: Directory.Documents,
        encoding: Encoding.UTF8
      });
      
      // Share the PDF
      await Share.share({
        title: `Invoice ${invoice.invoiceNumber}`,
        text: `Invoice for ${invoice.clientName}`,
        url: fileName,
        dialogTitle: 'Share Invoice'
      });
      
    } catch (error) {
      console.error('Error exporting PDF:', error);
      throw new Error('Failed to export PDF');
    }
  }

  async exportFromElement(elementId: string, filename: string): Promise<void> {
    const element = document.getElementById(elementId);
    if (!element) {
      throw new Error('Element not found');
    }

    const canvas = await html2canvas(element);
    const imgData = canvas.toDataURL('image/png');
    
    const pdf = new jsPDF();
    const imgWidth = 210;
    const pageHeight = 295;
    const imgHeight = (canvas.height * imgWidth) / canvas.width;
    let heightLeft = imgHeight;
    
    let position = 0;
    
    pdf.addImage(imgData, 'PNG', 0, position, imgWidth, imgHeight);
    heightLeft -= pageHeight;
    
    while (heightLeft >= 0) {
      position = heightLeft - imgHeight;
      pdf.addPage();
      pdf.addImage(imgData, 'PNG', 0, position, imgWidth, imgHeight);
      heightLeft -= pageHeight;
    }
    
    const pdfData = pdf.output('datauristring');
    
    await Filesystem.writeFile({
      path: filename,
      data: pdfData.split(',')[1],
      directory: Directory.Documents,
      encoding: Encoding.UTF8
    });
  }
}

export const pdfService = new PDFService();
```

### 10. Create src/pages/Login.tsx

```typescript
import React, { useState } from 'react';
import {
  IonContent,
  IonHeader,
  IonPage,
  IonTitle,
  IonToolbar,
  IonItem,
  IonLabel,
  IonInput,
  IonButton,
  IonCard,
  IonCardContent,
  IonCardHeader,
  IonCardTitle,
  IonToast,
  IonSpinner
} from '@ionic/react';
import { useAuth } from '../contexts/AuthContext';
import { useLanguage } from '../contexts/LanguageContext';

const Login: React.FC = () => {
  const { login, isLoading, error } = useAuth();
  const { t } = useLanguage();
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [showToast, setShowToast] = useState(false);

  const handleLogin = async () => {
    try {
      await login({ email, password });
    } catch (error) {
      setShowToast(true);
    }
  };

  return (
    <IonPage>
      <IonHeader>
        <IonToolbar>
          <IonTitle>{t('login.title', 'Login')}</IonTitle>
        </IonToolbar>
      </IonHeader>
      <IonContent className="ion-padding">
        <IonCard>
          <IonCardHeader>
            <IonCardTitle>{t('login.government_billing', 'Government Billing System')}</IonCardTitle>
          </IonCardHeader>
          <IonCardContent>
            <IonItem>
              <IonLabel position="stacked">{t('login.email', 'Email')}</IonLabel>
              <IonInput
                type="email"
                value={email}
                onIonInput={(e) => setEmail(e.detail.value!)}
                placeholder={t('login.email_placeholder', 'Enter your email')}
              />
            </IonItem>
            <IonItem>
              <IonLabel position="stacked">{t('login.password', 'Password')}</IonLabel>
              <IonInput
                type="password"
                value={password}
                onIonInput={(e) => setPassword(e.detail.value!)}
                placeholder={t('login.password_placeholder', 'Enter your password')}
              />
            </IonItem>
            <IonButton
              expand="full"
              onClick={handleLogin}
              disabled={isLoading || !email || !password}
              className="ion-margin-top"
            >
              {isLoading ? <IonSpinner /> : t('login.login_button', 'Login')}
            </IonButton>
            
            <div className="ion-margin-top ion-text-center">
              <p>{t('login.demo_credentials', 'Demo Credentials:')}</p>
              <p>Email: admin@gov.com</p>
              <p>Password: admin123</p>
            </div>
          </IonCardContent>
        </IonCard>
        
        <IonToast
          isOpen={showToast}
          onDidDismiss={() => setShowToast(false)}
          message={error || t('login.error', 'Login failed')}
          duration={3000}
          color="danger"
        />
      </IonContent>
    </IonPage>
  );
};

export default Login;
```

### 11. Create src/pages/Dashboard.tsx

```typescript
import React, { useState, useEffect } from 'react';
import {
  IonContent,
  IonHeader,
  IonPage,
  IonTitle,
  IonToolbar,
  IonCard,
  IonCardContent,
  IonCardHeader,
  IonCardTitle,
  IonGrid,
  IonRow,
  IonCol,
  IonButton,
  IonIcon,
  IonItem,
  IonLabel,
  IonList
} from '@ionic/react';
import { 
  addOutline, 
  documentTextOutline, 
  cashOutline, 
  timeOutline,
  peopleOutline
} from 'ionicons/icons';
import { useAuth } from '../contexts/AuthContext';
import { useLanguage } from '../contexts/LanguageContext';
import { invoiceService } from '../services/invoiceService';
import { Invoice, InvoiceStatus } from '../types/invoice';
import { useHistory } from 'react-router-dom';

const Dashboard: React.FC = () => {
  const { user } = useAuth();
  const { t } = useLanguage();
  const history = useHistory();
  const [invoices, setInvoices] = useState<Invoice[]>([]);
  const [stats, setStats] = useState({
    total: 0,
    pending: 0,
    paid: 0,
    overdue: 0,
    totalAmount: 0
  });

  useEffect(() => {
    loadDashboardData();
  }, []);

  const loadDashboardData = async () => {
    try {
      const invoiceData = await invoiceService.getInvoices();
      setInvoices(invoiceData);
      
      const stats = {
        total: invoiceData.length,
        pending: invoiceData.filter(inv => inv.status === InvoiceStatus.PENDING).length,
        paid: invoiceData.filter(inv => inv.status === InvoiceStatus.PAID).length,
        overdue: invoiceData.filter(inv => inv.status === InvoiceStatus.OVERDUE).length,
        totalAmount: invoiceData.reduce((sum, inv) => sum + inv.total, 0)
      };
      
      setStats(stats);
    } catch (error) {
      console.error('Error loading dashboard data:', error);
    }
  };

  const recentInvoices = invoices.slice(0, 5);

  return
```
