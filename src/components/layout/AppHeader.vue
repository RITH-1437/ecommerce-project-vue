<template>
  <header class="app-header">
    <div class="container">
      <button type="button" class="nav-brand" @click="goToHome" :aria-label="`${logoText} home`">
        <span class="brand-icon" aria-hidden="true"><i class="fab fa-apple"></i></span>
        <span class="brand-text">{{ logoText }}</span>
      </button>
      <div v-if="showSearch" class="search-container">
        <input
          type="text"
          :placeholder="searchPlaceholder"
          aria-label="Search products"
          class="search-input"
          v-model="searchQuery"
          @input="$emit('search', searchQuery)"
        />
        <span class="search-icon" aria-hidden="true">🔍</span>
      </div>
      <nav class="nav-menu" aria-label="Primary navigation">
        <router-link to="/iphone" class="nav-link">iPhone</router-link>
        <router-link to="/ipad" class="nav-link">iPad</router-link>
        <router-link to="/macbook" class="nav-link">MacBook</router-link>
        <router-link to="/watch" class="nav-link">Watch</router-link>
        <router-link to="/airpods" class="nav-link">AirPods</router-link>
        <router-link
          v-if="isLoggedIn && userRole === 'admin'"
          to="/admin/overview"
          class="nav-link dashboard"
          >Dashboard</router-link
        >
      </nav>
      <div class="header-actions">
        <button
          v-if="showCart"
          type="button"
          class="cart-icon"
          @click="goToCart"
          :aria-label="`Shopping cart (${cartStore.itemCount} items)`"
        >
          <span class="icon" aria-hidden="true">🛒</span>
          <span v-if="cartStore.itemCount > 0" class="cart-count" aria-hidden="true">{{ cartStore.itemCount }}</span>
        </button>
        <!-- Show auth buttons when not logged in -->
        <div v-if="showProfile && !isLoggedIn" class="auth-buttons">
          <router-link to="/auth" class="auth-btn login">Sign In</router-link>
        </div>

        <!-- Show profile dropdown when logged in -->
        <div
          v-if="showProfile && isLoggedIn"
          class="profile-dropdown"
          ref="profileDropdown"
          @keydown.escape="isDropdownOpen = false"
        >
          <button
            type="button"
            class="profile-icon"
            @click="toggleDropdown"
            :aria-expanded="isDropdownOpen"
            aria-haspopup="menu"
            aria-label="Account menu"
          >
            <img
              v-if="authStore.user?.picture"
              :src="authStore.user.picture"
              :alt="userName"
              class="profile-image"
            />
            <span v-else class="icon" aria-hidden="true">{{ userAvatar }}</span>
          </button>
          <div class="dropdown-menu" :class="{ show: isDropdownOpen }" role="menu">
            <div class="dropdown-header">
              <div class="user-avatar">
                <img
                  v-if="authStore.user?.picture"
                  :src="authStore.user.picture"
                  :alt="userName"
                  class="avatar-image"
                />
                <span v-else class="avatar-text" aria-hidden="true">{{ userAvatar }}</span>
              </div>
              <div class="user-info">
                <div class="user-name">{{ userName }}</div>
                <div class="user-email">{{ userEmail }}</div>
                <div v-if="isGoogleUser" class="user-provider">
                  <span class="provider-icon" aria-hidden="true">🔗</span>
                  <span>Google Account</span>
                </div>
              </div>
            </div>
            <div class="dropdown-divider"></div>
            <button v-if="userRole === 'admin'" type="button" role="menuitem" class="dropdown-item" @click="goToDashboard">
              <span class="item-icon" aria-hidden="true">📊</span>
              <span>Admin Dashboard</span>
            </button>
            <button type="button" role="menuitem" class="dropdown-item" @click="viewProfile">
              <span class="item-icon" aria-hidden="true">👨‍💼</span>
              <span>My Profile</span>
            </button>
            <button type="button" role="menuitem" class="dropdown-item" @click="viewOrders">
              <span class="item-icon" aria-hidden="true">📦</span>
              <span>My Orders</span>
            </button>
            <button type="button" role="menuitem" class="dropdown-item" @click="viewSettings">
              <span class="item-icon" aria-hidden="true">⚙️</span>
              <span>Settings</span>
            </button>
            <div class="dropdown-divider"></div>
            <button type="button" role="menuitem" class="dropdown-item logout" @click="logout">
              <span class="item-icon" aria-hidden="true">🚪</span>
              <span>Logout</span>
            </button>
          </div>
        </div>
      </div>
    </div>
  </header>
</template>

<script>
import { useCartStore } from '@/stores/counter.js'
import { useAuthStore } from '@/stores/auth.js'
import { useGoogleAuth } from '@/composables/useGoogleAuth.js'
import Swal from 'sweetalert2'

export default {
  name: 'AppHeader',
  setup() {
    const cartStore = useCartStore()
    const authStore = useAuthStore()
    const { signOut } = useGoogleAuth()

    return {
      cartStore,
      authStore,
      googleSignOut: signOut,
    }
  },
  props: {
    showSearch: {
      type: Boolean,
      default: true,
    },
    showProfile: {
      type: Boolean,
      default: true,
    },
    showCart: {
      type: Boolean,
      default: true,
    },
    logoText: {
      type: String,
      default: 'Apple Store',
    },
    searchPlaceholder: {
      type: String,
      default: 'Search products...',
    },
    theme: {
      type: String,
      default: 'light',
      validator: (value) => ['light', 'dark'].includes(value),
    },
  },
  data() {
    return {
      searchQuery: '',
      isDropdownOpen: false,
    }
  },
  computed: {
    userName() {
      return this.authStore.userName || 'Guest'
    },
    userEmail() {
      return this.authStore.user?.email || 'guest@example.com'
    },
    isLoggedIn() {
      return this.authStore.isLoggedIn
    },
    userRole() {
      return this.authStore.user?.role || null
    },
    userAvatar() {
      // Show Google profile picture if available, otherwise use initials
      if (this.authStore.user?.picture) {
        return this.authStore.user.picture
      }
      return this.authStore.userInitials || '👤'
    },
    isGoogleUser() {
      return this.authStore.user?.provider === 'google'
    },
  },
  mounted() {
    document.addEventListener('click', this.handleClickOutside)
  },
  beforeUnmount() {
    document.removeEventListener('click', this.handleClickOutside)
  },
  methods: {
    toggleDropdown() {
      this.isDropdownOpen = !this.isDropdownOpen
    },
    handleClickOutside(event) {
      if (this.$refs.profileDropdown && !this.$refs.profileDropdown.contains(event.target)) {
        this.isDropdownOpen = false
      }
    },
    viewProfile() {
      this.isDropdownOpen = false

      // Show user profile information
      const user = this.authStore.user
      Swal.fire({
        title: 'My Profile',
        html: `
          <div style="text-align: left; padding: 10px;">
            <div style="display: flex; align-items: center; gap: 15px; margin-bottom: 20px;">
              ${user?.picture ? `<img src="${user.picture}" style="width: 60px; height: 60px; border-radius: 50%; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" alt="Profile" />` : `<div style="width: 60px; height: 60px; border-radius: 50%; background: linear-gradient(135deg, #667eea, #764ba2); display: flex; align-items: center; justify-content: center; color: white; font-size: 24px; font-weight: bold;">${this.userAvatar}</div>`}
              <div>
                <h3 style="margin: 0; color: #1d1d1f; font-size: 1.2rem;">${user?.name || 'User'}</h3>
                <p style="margin: 5px 0; color: #86868b; font-size: 0.9rem;">${user?.email || 'No email'}</p>
                ${user?.provider === 'google' ? '<p style="margin: 5px 0; color: #34c759; font-size: 0.85rem;"><span>🔗</span> Google Account</p>' : ''}
              </div>
            </div>
            <div style="background: #f5f5f7; padding: 15px; border-radius: 8px;">
              <p style="margin: 5px 0; color: #1d1d1f;"><strong>Role:</strong> ${user?.role || 'Customer'}</p>
              <p style="margin: 5px 0; color: #1d1d1f;"><strong>Member since:</strong> ${user?.loginTime ? new Date(user.loginTime).toLocaleDateString() : 'N/A'}</p>
            </div>
          </div>
        `,
        icon: 'info',
        confirmButtonColor: '#667eea',
        confirmButtonText: 'Close',
        width: 450,
      })
    },
    viewOrders() {
      this.isDropdownOpen = false

      // Check if user is admin
      if (this.userRole === 'admin') {
        this.$router.push('/admin/orders')
      } else {
        // Route customers to their orders page
        this.$router.push('/my-orders')
      }
    },
    viewSettings() {
      this.isDropdownOpen = false

      // Check if user is admin
      if (this.userRole === 'admin') {
        this.$router.push('/admin/settings')
      } else {
        // For regular customers, show a settings dialog
        Swal.fire({
          title: '⚙️ Settings',
          html: `
            <div style="text-align: left; padding: 15px;">
              <div style="margin-bottom: 20px;">
                <h4 style="color: #1d1d1f; margin-bottom: 10px;">Account Settings</h4>
                <p style="color: #86868b; font-size: 0.9rem; margin: 5px 0;">• Profile Information</p>
                <p style="color: #86868b; font-size: 0.9rem; margin: 5px 0;">• Password & Security</p>
                <p style="color: #86868b; font-size: 0.9rem; margin: 5px 0;">• Notification Preferences</p>
                <p style="color: #86868b; font-size: 0.9rem; margin: 5px 0;">• Payment Methods</p>
              </div>
              <div style="background: #f5f5f7; padding: 12px; border-radius: 8px; text-align: center;">
                <p style="color: #667eea; font-size: 0.9rem; margin: 0;">Full settings page coming soon!</p>
              </div>
            </div>
          `,
          confirmButtonColor: '#667eea',
          confirmButtonText: 'Close',
          width: 400,
        })
      }
    },
    goToDashboard() {
      this.isDropdownOpen = false
      this.$router.push('/admin/overview')
    },
    goToCart() {
      this.$router.push('/checkout/cart')
    },

    goToHome() {
      // Force page reload by using window.location
      window.location.href = '/'
    },
    async logout() {
      this.isDropdownOpen = false

      try {
        // Use Google sign out if user signed in with Google
        if (this.isGoogleUser) {
          await this.googleSignOut()
        }

        // Clear auth store
        this.authStore.logout()

        // Redirect to home page
        this.$router.push('/')

        console.log('User logged out successfully')
        this.$emit('logout')
      } catch (error) {
        console.error('Logout error:', error)
        // Fallback logout
        this.authStore.logout()
        this.$router.push('/')
      }
    },
  },
  emits: ['search', 'logout'],
}
</script>

<style scoped>
.app-header {
  background: white;
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
  position: sticky;
  top: 0;
  z-index: 100;
  backdrop-filter: blur(20px);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 60px;
}

.nav-brand {
  display: flex;
  align-items: center;
  gap: 8px;
  background: transparent;
  border: none;
  padding: 0;
  font-family: inherit;
  font-size: 22px;
  font-weight: 700;
  color: #1d1d1f;
  text-decoration: none;
  transition: all 0.3s ease;
  cursor: pointer;
}

.nav-brand:hover {
  color: #0071e3;
}

.brand-icon {
  font-size: 1.8rem;
  color: #0071e3;
  transition: all 0.3s ease;
}

.nav-brand:hover .brand-icon {
  color: #0056b3;
  transform: scale(1.05);
}

.brand-text {
  font-size: 22px;
  font-weight: 700;
}

.search-container {
  position: relative;
  flex: 1;
  max-width: 400px;
  margin: 0 40px;
}

.search-input {
  width: 100%;
  padding: 10px 40px 10px 16px;
  border: 2px solid #f5f5f7;
  border-radius: 25px;
  outline: none;
  font-size: 14px;
  background: #f5f5f7;
  transition: all 0.3s ease;
}

.search-input:focus:not(:focus-visible) {
  border-color: #0071e3;
  background: white;
  box-shadow: 0 0 0 4px rgba(0, 113, 227, 0.1);
}

.search-input:focus-visible {
  outline: 3px solid #0071e3;
  outline-offset: 2px;
  border-color: #0071e3;
  background: white;
}

.search-icon {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  color: #86868b;
  pointer-events: none;
}

.nav-menu {
  display: flex;
  gap: 32px;
}

.nav-link {
  color: #1d1d1f;
  text-decoration: none;
  font-weight: 500;
  font-size: 15px;
  transition: all 0.3s ease;
  position: relative;
}

.nav-link:hover,
.nav-link.router-link-active {
  color: #0071e3;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: -8px;
  left: 0;
  width: 0;
  height: 2px;
  background: #0071e3;
  transition: width 0.3s ease;
}

.nav-link.router-link-active::after {
  width: 100%;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 16px;
}

.cart-icon {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  border: none;
  padding: 0;
  border-radius: 50%;
  background: #f5f5f7;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  z-index: 1;
}

.cart-icon::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, #0066cc, #0077ed);
  opacity: 0;
  border-radius: 50%;
  transition: opacity 0.3s ease;
}

.cart-icon:hover {
  background: #e8e8ed;
  transform: scale(1.1) translateY(-2px);
  box-shadow: 0 8px 25px rgba(0, 102, 204, 0.2);
}

.cart-icon:hover::before {
  opacity: 0.1;
}

.cart-icon:active {
  transform: scale(0.95);
}

.cart-icon .icon {
  font-size: 18px;
  position: relative;
  z-index: 1;
  transition: transform 0.3s ease;
}

.cart-icon:hover .icon {
  transform: scale(1.1);
  animation: wiggle 0.6s ease;
}

@keyframes wiggle {
  0%,
  100% {
    transform: rotate(0deg) scale(1.1);
  }
  25% {
    transform: rotate(-3deg) scale(1.1);
  }
  75% {
    transform: rotate(3deg) scale(1.1);
  }
}

.cart-count {
  position: absolute;
  top: -8px;
  right: -8px;
  background: linear-gradient(135deg, #ff3b30, #ff6b6b);
  color: white;
  border-radius: 12px;
  width: 22px;
  height: 22px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: 700;
  box-shadow: 0 3px 12px rgba(255, 59, 48, 0.5);
  animation: pulse 2s infinite;
  z-index: 10;
  border: 2px solid white;
}

@keyframes pulse {
  0%,
  100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.1);
  }
}

.auth-buttons {
  display: flex;
  gap: 12px;
}

.auth-btn {
  padding: 10px 20px;
  border-radius: 25px;
  text-decoration: none;
  font-weight: 600;
  font-size: 14px;
  transition: all 0.3s ease;
  border: 2px solid transparent;
}

.auth-btn.login {
  background: #0071e3;
  color: white;
}

.auth-btn.login:hover {
  background: #0056b3;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(0, 113, 227, 0.3);
}

.profile-dropdown {
  position: relative;
  display: inline-block;
}

.profile-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  border: none;
  padding: 0;
  border-radius: 50%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  cursor: pointer;
  transition: all 0.3s ease;
}

.profile-icon:hover {
  transform: scale(1.05);
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
}

.profile-icon .icon {
  font-size: 18px;
  color: white;
}

.dropdown-menu {
  position: absolute;
  top: calc(100% + 8px);
  right: 0;
  width: 280px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15);
  opacity: 0;
  visibility: hidden;
  transform: translateY(-10px);
  transition: all 0.3s ease;
  z-index: 1000;
  border: 1px solid #f0f0f0;
}

.dropdown-menu.show {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

.dropdown-header {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 20px;
  background: #f8f9fa;
  border-radius: 12px 12px 0 0;
}

.user-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  color: white;
}

.user-info {
  flex: 1;
}

.user-name {
  font-size: 16px;
  font-weight: 600;
  color: #1d1d1f;
  margin-bottom: 2px;
}

.user-email {
  font-size: 13px;
  color: #86868b;
}

.user-provider {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 11px;
  color: #0071e3;
  margin-top: 4px;
}

.provider-icon {
  font-size: 10px;
}

.profile-image,
.avatar-image {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
}

.avatar-text {
  font-size: 18px;
  color: white;
}

.dropdown-divider {
  height: 1px;
  background: #f0f0f0;
  margin: 8px 0;
}

.dropdown-item {
  width: 100%;
  background: transparent;
  border: none;
  text-align: left;
  font-family: inherit;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 20px;
  cursor: pointer;
  transition: all 0.2s ease;
  font-size: 14px;
  color: #1d1d1f;
}

.dropdown-item:hover {
  background: #f5f5f7;
}

.dropdown-item.logout {
  color: #ff3b30;
}

.dropdown-item.logout:hover {
  background: #fff5f5;
}

.item-icon {
  font-size: 16px;
  width: 20px;
  text-align: center;
}

@media (max-width: 768px) {
  /* Compact two-row header: brand + actions, then search and a scrollable nav */
  .container {
    flex-wrap: wrap;
    height: auto;
    padding: 12px 16px;
    gap: 12px;
  }

  .nav-brand {
    order: 1;
    flex: 1 1 auto;
    min-width: 0;
    font-size: 20px;
  }

  .header-actions {
    order: 2;
  }

  .search-container {
    order: 3;
    flex: 1 1 100%;
    margin: 0;
    max-width: none;
  }

  .nav-menu {
    order: 4;
    flex: 1 1 100%;
    gap: 20px;
    flex-wrap: nowrap;
    justify-content: flex-start;
    overflow-x: auto;
    padding-bottom: 4px;
    scrollbar-width: none;
    -ms-overflow-style: none;
    -webkit-overflow-scrolling: touch;
  }

  .nav-menu::-webkit-scrollbar {
    display: none;
  }

  .nav-link {
    white-space: nowrap;
  }

  .auth-buttons {
    gap: 8px;
  }

  .auth-btn {
    padding: 8px 16px;
    font-size: 13px;
  }

  .dropdown-menu {
    right: -4px;
    width: min(280px, calc(100vw - 32px));
  }
}

/* Keyboard affordances for header controls */
.nav-brand:focus-visible,
.cart-icon:focus-visible,
.profile-icon:focus-visible,
.dropdown-item:focus-visible {
  outline: 3px solid #0071e3;
  outline-offset: 3px;
}

/* Dashboard Navigation Styling */
.nav-link.dashboard {
  background: linear-gradient(135deg, #007aff, #0051d5);
  color: white;
  border-radius: 8px;
  padding: 8px 16px;
  margin-left: 12px;
  font-weight: 600;
  transition: all 0.3s ease;
}

.nav-link.dashboard:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(0, 122, 255, 0.3);
}

.nav-link.dashboard::after {
  display: none;
}
</style>
