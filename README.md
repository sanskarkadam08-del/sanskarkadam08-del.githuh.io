```react
import React, { useState, useEffect, useMemo, useRef } from 'react';
import {
  ShoppingBag,
  Menu,
  X,
  Phone,
  MapPin,
  Instagram,
  CheckCircle2,
  Clock,
  Sparkles,
  Heart,
  ShieldCheck,
  Truck,
  Plus,
  Minus,
  Trash2,
  ArrowRight,
  ChevronRight,
  Search,
  Lock,
  Unlock,
  Package,
  Edit3,
  Upload,
  AlertCircle,
  MessageCircle,
  ChefHat,
  Wheat,
  Home as HomeIcon,
  Store,
  Info,
  HelpCircle,
  LogOut,
  Check,
  Eye,
  EyeOff,
  SlidersHorizontal,
  Send
} from 'lucide-react';
import { initializeApp } from 'firebase/app';
import {
  getAuth,
  signInAnonymously,
  signInWithCustomToken,
  onAuthStateChanged
} from 'firebase/auth';
import {
  getFirestore,
  collection,
  doc,
  setDoc,
  addDoc,
  updateDoc,
  deleteDoc,
  onSnapshot
} from 'firebase/firestore';

// ============================================================================
// 1. FIREBASE INITIALIZATION (Zero-Cost Cloud Persistence with Safe Fallback)
// ============================================================================
let db = null;
let auth = null;
let appId = 'the-golden-crust-nashik';

try {
  if (typeof __firebase_config !== 'undefined' && __firebase_config) {
    const firebaseConfig = JSON.parse(__firebase_config);
    const app = initializeApp(firebaseConfig);
    auth = getAuth(app);
    db = getFirestore(app);
  }
  if (typeof __app_id !== 'undefined' && __app_id) {
    appId = __app_id;
  }
} catch (err) {
  console.warn('Firebase initialization skipped or offline:', err);
}

// ============================================================================
// 2. INITIAL CATALOGUE DATA (STRICTLY MATCHING EXACT PRICES, UNITS & RULES)
// ============================================================================
const INITIAL_PRODUCTS = [
  // Category 1: Buns and Bread
  {
    id: 'prod-sesame-bun',
    name: 'Sesame Bun',
    category: 'Buns and Bread',
    price: 70,
    unit: 'per piece',
    description:
      'Soft, pillowy handcrafted burger & dinner buns generously topped with toasted white sesame seeds. Baked fresh with zero preservatives.',
    image:
      'https://images.unsplash.com/photo-1586444248902-2f64eddc13df?auto=format&fit=crop&w=800&q=80',
    status: 'Available', // 'Available' | 'Sold Out' | 'Preorder Only'
    featured: true,
    variants: [],
    requiresConfirmation: false
  },
  {
    id: 'prod-corn-bun',
    name: 'Corn Bun',
    category: 'Buns and Bread',
    price: 80,
    unit: 'per piece',
    description:
      'Golden, tender artisanal buns studded with sweet corn kernels and delicate herbs. Soft crumb baked personally in small batches.',
    image:
      'https://images.unsplash.com/photo-1509440159596-0249088772ff?auto=format&fit=crop&w=800&q=80',
    status: 'Available',
    featured: true,
    variants: ['Classic Sweet Corn', 'Herb & Sweet Corn'],
    requiresConfirmation: false
  },
  {
    id: 'prod-pav-6',
    name: 'Pav (Pack of 6)',
    category: 'Buns and Bread',
    price: 45,
    unit: 'for 6 pieces',
    description:
      'Authentic, feather-light Mumbai & Nashik style ladi pav. Baked fresh without any chemical improvers or preservatives.',
    image:
      'https://images.unsplash.com/photo-1608198093002-ad4e005484ec?auto=format&fit=crop&w=800&q=80',
    status: 'Available',
    featured: false,
    variants: [],
    requiresConfirmation: false
  },
  {
    id: 'prod-pav-12',
    name: 'Pav (Pack of 12)',
    category: 'Buns and Bread',
    price: 80,
    unit: 'for 12 pieces',
    description:
      'Family pack of 12 soft, fluffy homemade ladi pav. Ideal for pav bhaji, vada pav, or warm buttered chai-time snacking.',
    image:
      'https://images.unsplash.com/photo-1549931319-a545dcf3bc73?auto=format&fit=crop&w=800&q=80',
    status: 'Available',
    featured: false,
    variants: [],
    requiresConfirmation: false
  },
  {
    id: 'prod-focaccia',
    name: 'Focaccia',
    category: 'Buns and Bread',
    price: 75,
    unit: 'per slice',
    description:
      'Rustic Italian flatbread slow-fermented for airy texture and enriched with pure olive oil, rosemary, and flaky sea salt.',
    image:
      'https://images.unsplash.com/photo-1573140401552-3fab0b24306f?auto=format&fit=crop&w=800&q=80',
    status: 'Available',
    featured: true,
    variants: [],
    requiresConfirmation: false
  },

  // Category 2: Cakes and Bakery Snacks
  {
    id: 'prod-cinnamon-roll',
    name: 'Cinnamon Roll',
    category: 'Cakes and Bakery Snacks',
    price: 70,
    unit: 'per piece',
    description:
      'Warm, spiraled brioche dough swirled with aromatic cinnamon and brown sugar, baked to a tender golden glaze.',
    image:
      'https://images.unsplash.com/photo-1509365465985-25d11c17e812?auto=format&fit=crop&w=800&q=80',
    status: 'Available',
    featured: true,
    variants: [],
    requiresConfirmation: false
  },
  {
    id: 'prod-choc-muffin',
    name: 'Chocolate Muffin',
    category: 'Cakes and Bakery Snacks',
    price: 65,
    unit: 'per piece',
    description:
      'Rich, moist cocoa muffin baked from scratch with pure ingredients and zero artificial preservatives.',
    image:
      'https://images.unsplash.com/photo-1607958996333-41aef7caefaa?auto=format&fit=crop&w=800&q=80',
    status: 'Available',
    featured: false,
    variants: [],
    requiresConfirmation: false
  },
  {
    id: 'prod-veg-pizza-roll',
    name: 'Vegetarian Pizza Roll',
    category: 'Cakes and Bakery Snacks',
    price: 75,
    unit: 'per piece',
    description:
      'Soft baked savory roll stuffed with tangy house-seasoned tomato sauce, garden vegetables, and melted cheese.',
    image:
      'https://images.unsplash.com/photo-1513104890138-7c749659a591?auto=format&fit=crop&w=800&q=80',
    status: 'Available',
    featured: false,
    variants: [],
    requiresConfirmation: false
  },
  {
    id: 'prod-puffs',
    name: 'Puffs',
    category: 'Cakes and Bakery Snacks',
    price: 50,
    unit: 'per piece',
    description:
      'Crisp, multi-layered flaky puff pastry baked golden brown. Choose from our freshly prepared filling options.',
    image:
      'https://images.unsplash.com/photo-1626094309830-abbb0c99da4a?auto=format&fit=crop&w=800&q=80',
    status: 'Available',
    featured: true,
    variants: ['Classic Veg Masala', 'Paneer Filling'],
    requiresConfirmation: false
  },

  // Category 3: Cookies, Biscuits and Toast
  {
    id: 'prod-choc-chip-cookie',
    name: 'Chocolate Chip Cookies',
    category: 'Cookies, Biscuits and Toast',
    price: 120,
    unit: 'per piece',
    description:
      'Thick, chewy artisan cookie loaded with rich chocolate chunks, crisp golden edges, and a soft buttery center.',
    image:
      'https://images.unsplash.com/photo-1499636136210-6f4ee915583e?auto=format&fit=crop&w=800&q=80',
    status: 'Available',
    featured: true,
    variants: [],
    requiresConfirmation: false
  },
  {
    id: 'prod-regular-toast',
    name: 'Regular Toast',
    category: 'Cookies, Biscuits and Toast',
    price: 120,
    unit: 'per 250 g',
    description:
      'Twice-baked crunchy golden bakery rusks—the ideal companion for your morning and evening Nashik chai.',
    image:
      'https://images.unsplash.com/photo-1598373182133-52452f7691ef?auto=format&fit=crop&w=800&q=80',
    status: 'Available',
    featured: false,
    variants: [],
    requiresConfirmation: false
  },
  {
    id: 'prod-normal-biscuits',
    name: 'Normal Biscuits',
    category: 'Cookies, Biscuits and Toast',
    price: 130,
    unit: 'per 250 g',
    description:
      'Classic melt-in-the-mouth homemade bakery biscuits baked fresh with pure ingredients and zero preservatives.',
    image:
      'https://images.unsplash.com/photo-1558961363-fa8fdf82db35?auto=format&fit=crop&w=800&q=80',
    status: 'Available',
    featured: false,
    variants: [],
    requiresConfirmation: false
  },
  {
    id: 'prod-coconut-biscuits',
    name: 'Coconut Biscuits',
    category: 'Cookies, Biscuits and Toast',
    price: 130,
    unit: 'per 250 g',
    description:
      'Fragrant, crisp golden biscuits packed with sweet desiccated coconut and baked to perfection.',
    image:
      'https://images.unsplash.com/photo-1618923850107-d1a234d7a73a?auto=format&fit=crop&w=800&q=80',
    status: 'Available',
    featured: false,
    variants: [],
    requiresConfirmation: false
  },
  {
    id: 'prod-jelly-biscuits',
    name: 'Jelly Biscuits',
    category: 'Cookies, Biscuits and Toast',
    price: 120,
    unit: 'per 250 g',
    description:
      'Nostalgic buttery shortbread-style biscuits crowned with a jewel-like fruit jelly center.',
    image:
      'https://images.unsplash.com/photo-1590080875515-8a3a8dc5735e?auto=format&fit=crop&w=800&q=80',
    status: 'Available',
    featured: false,
    variants: [],
    requiresConfirmation: false
  },
  {
    id: 'prod-jeera-biscuits',
    name: 'Jeera Biscuits',
    category: 'Cookies, Biscuits and Toast',
    price: null, // Explicitly unspecified: Contact for Price / Requires Confirmation
    unit: 'per 250 g',
    description:
      'Savory-sweet roasted cumin (jeera) biscuits baked in small batches. Available on request—please contact us for current batch pricing.',
    image:
      'https://images.unsplash.com/photo-1606313564200-e75d5e30476c?auto=format&fit=crop&w=800&q=80',
    status: 'Preorder Only',
    featured: false,
    variants: [],
    requiresConfirmation: true
  }
];

const CATEGORIES = [
  'Buns and Bread',
  'Cakes and Bakery Snacks',
  'Cookies, Biscuits and Toast'
];

const ORDER_STATUSES = [
  'New Order',
  'Confirmed',
  'Preparing',
  'Ready for Delivery',
  'Delivered',
  'Cancelled'
];

const WHATSAPP_NUMBER = '917058116412';
const WHATSAPP_DISPLAY = '+91 7058116412';
const INSTAGRAM_URL = 'https://www.instagram.com/bakedbygoldencrust';
const MAX_QTY_PER_ITEM = 20;

// ============================================================================
// 3. DEFAULT ARTISAN LOGO COMPONENT (Supports Custom Uploaded Logo Override)
// ============================================================================
const BrandLogo = ({ customLogo, size = 'md' }) => {
  const dimensions =
    size === 'lg'
      ? 'w-20 h-20 sm:w-24 sm:h-24'
      : size === 'sm'
      ? 'w-9 h-9'
      : 'w-11 h-11 sm:w-12 sm:h-12';

  if (customLogo) {
    return (
      <img
        src={customLogo}
        alt="The Golden Crust Logo"
        className={`${dimensions} rounded-full object-cover border-2 border-[#D4A359] shadow-md bg-[#FDF8F2]`}
      />
    );
  }

  return (
    <div
      className={`${dimensions} rounded-full bg-gradient-to-br from-[#5D3A29] to-[#3E2723] border-2 border-[#D4A359] flex items-center justify-center shadow-md shrink-0 relative overflow-hidden`}
      aria-label="The Golden Crust Crest"
    >
      <svg
        viewBox="0 0 100 100"
        className="w-4/5 h-4/5 text-[#F6D58E]"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
      >
        <circle
          cx="50"
          cy="50"
          r="44"
          stroke="currentColor"
          strokeWidth="1.5"
          strokeDasharray="3 3"
          opacity="0.7"
        />
        {/* Artisan Loaf Dome */}
        <path
          d="M24 62C24 44 35 34 50 34C65 34 76 44 76 62H24Z"
          fill="#D4A359"
          fillOpacity="0.25"
          stroke="currentColor"
          strokeWidth="2.5"
          strokeLinecap="round"
        />
        {/* Bread Scoring Slashes */}
        <path
          d="M39 43L44 51M50 40L50 51M61 43L56 51"
          stroke="currentColor"
          strokeWidth="2.2"
          strokeLinecap="round"
        />
        {/* Wheat Stalk Base */}
        <path
          d="M30 70C42 74 58 74 70 70"
          stroke="currentColor"
          strokeWidth="2"
          strokeLinecap="round"
        />
        <circle cx="50" cy="23" r="2.5" fill="currentColor" />
      </svg>
    </div>
  );
};

// ============================================================================
// 4. MAIN APPLICATION COMPONENT
// ============================================================================
export default function App() {
  // Navigation state covering all 11 views
  const [activePage, setActivePage] = useState('home');
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);
  const [cartDrawerOpen, setCartDrawerOpen] = useState(false);

  // Firebase Auth user
  const [user, setUser] = useState(null);

  // Store Data State (Products, Orders, Settings)
  const [products, setProducts] = useState(INITIAL_PRODUCTS);
  const [orders, setOrders] = useState([]);
  const [storeSettings, setStoreSettings] = useState({
    customLogo: '',
    adminPassword: ''
  });

  // Cart State: Array of { cartKey, productId, name, price, unit, variant, quantity, image, requiresConfirmation }
  const [cart, setCart] = useState([]);

  // Toast notification state (No alert() / confirm() allowed)
  const [toast, setToast] = useState(null);

  // Search & Filter state for Shop All
  const [searchQuery, setSearchQuery] = useState('');
  const [selectedCategoryFilter, setSelectedCategoryFilter] = useState('All');

  // Checkout Form State
  const [checkoutForm, setCheckoutForm] = useState({
    fullName: '',
    mobile: '',
    address: '',
    notes: ''
  });
  const [checkoutStep, setCheckoutStep] = useState('form'); // 'form' | 'review' | 'confirmed'
  const [lastSubmittedOrder, setLastSubmittedOrder] = useState(null);
  const [isSubmittingOrder, setIsSubmittingOrder] = useState(false);

  // Admin Dashboard State
  const [isAdminAuthenticated, setIsAdminAuthenticated] = useState(false);
  const [adminPasswordInput, setAdminPasswordInput] = useState('');
  const [adminLoginError, setAdminLoginError] = useState('');
  const [adminTab, setAdminTab] = useState('orders'); // 'orders' | 'catalogue' | 'settings'
  const [orderStatusFilter, setOrderStatusFilter] = useState('All');

  // Admin Product Modal / Form State
  const [editingProduct, setEditingProduct] = useState(null); // null or product object
  const [isAddingProduct, setIsAddingProduct] = useState(false);
  const [deleteConfirmId, setDeleteConfirmId] = useState(null);

  // Contact / Bulk Inquiry Form State
  const [bulkForm, setBulkForm] = useState({
    name: '',
    phone: '',
    itemDetails: '',
    eventDate: ''
  });

  // Helper: Show non-blocking toast message
  const showToast = (message, type = 'success') => {
    setToast({ message, type, id: Date.now() });
    setTimeout(() => {
      setToast((prev) => (prev && Date.now() - prev.id >= 3400 ? null : prev));
    }, 3500);
  };

  // Smooth scroll to top when switching views
  const navigateTo = (page) => {
    setActivePage(page);
    setMobileMenuOpen(false);
    setCartDrawerOpen(false);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  };

  // ==========================================================================
  // 5. FIREBASE AUTHENTICATION & REAL-TIME LISTENERS
  // ==========================================================================
  useEffect(() => {
    if (!auth) return;
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) {
        console.warn('Auth error:', err);
      }
    };
    initAuth();
    const unsub = onAuthStateChanged(auth, (currentUser) => {
      setUser(currentUser);
    });
    return () => unsub();
  }, []);

  // Sync Products, Orders, and Settings from Firestore
  useEffect(() => {
    if (!db || !user) return;

    // 1. Products Listener
    const productsRef = collection(db, 'artifacts', appId, 'public', 'data', 'products');
    const unsubProducts = onSnapshot(
      productsRef,
      (snapshot) => {
        if (!snapshot.empty) {
          const loaded = snapshot.docs.map((d) => ({ id: d.id, ...d.data() }));
          // Keep consistent ordering
          loaded.sort((a, b) => (a.sortOrder ?? 99) - (b.sortOrder ?? 99));
          setProducts(loaded);
        } else {
          // Seed initial products once if empty
          INITIAL_PRODUCTS.forEach((prod, idx) => {
            setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'products', prod.id), {
              ...prod,
              sortOrder: idx
            }).catch(() => {});
          });
        }
      },
      (err) => console.warn('Products listener warning:', err)
    );

    // 2. Store Settings Listener (Logo & Admin Password)
    const settingsDocRef = doc(db, 'artifacts', appId, 'public', 'data', 'settings', 'storeConfig');
    const unsubSettings = onSnapshot(
      settingsDocRef,
      (docSnap) => {
        if (docSnap.exists()) {
          setStoreSettings((prev) => ({ ...prev, ...docSnap.data() }));
        }
      },
      (err) => console.warn('Settings listener warning:', err)
    );

    // 3. Orders Listener
    const ordersRef = collection(db, 'artifacts', appId, 'public', 'data', 'orders');
    const unsubOrders = onSnapshot(
      ordersRef,
      (snapshot) => {
        const fetchedOrders = snapshot.docs.map((d) => ({ id: d.id, ...d.data() }));
        fetchedOrders.sort((a, b) => (b.createdAtMs || 0) - (a.createdAtMs || 0));
        setOrders(fetchedOrders);
      },
      (err) => console.warn('Orders listener warning:', err)
    );

    return () => {
      unsubProducts();
      unsubSettings();
      unsubOrders();
    };
  }, [user]);

  // ==========================================================================
  // 6. CART LOGIC (Max 20 Units Rule, Variants, Unpriced Item Confirmation)
  // ==========================================================================
  const addToCart = (product, selectedVariant = '', qty = 1) => {
    if (product.status === 'Sold Out') {
      showToast(`${product.name} is currently Sold Out.`, 'error');
      return;
    }

    const variantLabel =
      selectedVariant || (product.variants && product.variants.length > 0 ? product.variants[0] : '');
    const cartKey = `${product.id}__${variantLabel}`;

    setCart((prevCart) => {
      const existingIndex = prevCart.findIndex((item) => item.cartKey === cartKey);
      if (existingIndex > -1) {
        const currentQty = prevCart[existingIndex].quantity;
        if (currentQty + qty > MAX_QTY_PER_ITEM) {
          showToast(
            `Maximum ${MAX_QTY_PER_ITEM} units per item allowed online. Contact us on WhatsApp for bulk orders!`,
            'warning'
          );
          const updated = [...prevCart];
          updated[existingIndex] = { ...updated[existingIndex], quantity: MAX_QTY_PER_ITEM };
          return updated;
        }
        const updated = [...prevCart];
        updated[existingIndex] = { ...updated[existingIndex], quantity: currentQty + qty };
        showToast(`Updated ${product.name} quantity in your basket.`);
        return updated;
      } else {
        const clampedQty = Math.min(qty, MAX_QTY_PER_ITEM);
        showToast(`Added ${product.name} to your basket!`);
        return [
          ...prevCart,
          {
            cartKey,
            productId: product.id,
            name: product.name,
            price: product.price,
            unit: product.unit,
            variant: variantLabel,
            quantity: clampedQty,
            image: product.image,
            status: product.status,
            requiresConfirmation: product.price === null || product.requiresConfirmation
          }
        ];
      }
    });
  };

  const updateCartQuantity = (cartKey, delta) => {
    setCart((prev) =>
      prev
        .map((item) => {
          if (item.cartKey !== cartKey) return item;
          const nextQty = item.quantity + delta;
          if (nextQty > MAX_QTY_PER_ITEM) {
            showToast(
              `Maximum ${MAX_QTY_PER_ITEM} units per product. For larger orders, contact Sakshi directly!`,
 
