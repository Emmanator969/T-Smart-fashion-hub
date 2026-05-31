import React, { useState } from 'react'; import { ShoppingBag, GraduationCap, Phone, MapPin, MessageCircle, ShoppingCart } from 'lucide-react';

export default function TsmartFashionHub() { const [cart, setCart] = useState([]); const products = [ { id: 1, name: 'Gowns', price: 20000 }, { id: 2, name: 'Skirts', price: 8000 }, { id: 3, name: 'Blouses', price: 20000 }, { id: 4, name: 'Corporate Wears', price: 20000 }, { id: 5, name: 'Native Wears', price: 20000 } ];

const addToCart = (product) => setCart([...cart, product]); const checkout = () => { window.location.href = 'https://paystack.com'; };

return ( <div className='min-h-screen bg-white text-black'> <header className='bg-black text-white p-6 flex justify-between items-center'> <h1 className='text-3xl font-bold'>Tsmart Fashion Hub</h1> <div className='flex gap-4'> <a href='https://wa.me/2348023775062' className='bg-yellow-500 px-4 py-2 rounded-xl'>WhatsApp</a> <button className='relative'> <ShoppingCart /> <span>{cart.length}</span> </button> </div> </header>

<section className='text-center py-20 bg-black text-white'>
    <h2 className='text-5xl font-bold'>Luxury Fashion. Professional Excellence.</h2>
  </section>

  <section className='p-10 grid md:grid-cols-3 gap-6'>
    {products.map((p) => (
      <div key={p.id} className='border p-6 rounded-2xl'>
        <ShoppingBag />
        <h4>{p.name}</h4>
        <p>₦{p.price.toLocaleString()}</p>
        <button onClick={() => addToCart(p)} className='bg-black text-white px-4 py-2 rounded-xl'>Add to Cart</button>
      </div>
    ))}
  </section>

  <section className='p-10 bg-yellow-50'>
    <h3 className='text-3xl font-bold'>Academy Enrollment</h3>
    <p>Professional Sewing & Garment Construction — ₦50,000</p>
    <button onClick={checkout} className='bg-black text-white px-4 py-2 rounded-xl'>Pay & Enroll</button>
  </section>

  <section className='p-10'>
    <button onClick={checkout} className='bg-yellow-500 px-6 py-3 rounded-xl'>Proceed to Checkout</button>
  </section>

  <footer className='bg-black text-white p-10'>
    <p><MapPin className='inline'/> 5 Bola Ajibola St, Off Allen, Ikeja, Lagos</p>
    <p><Phone className='inline'/> 08147499813</p>
    <p><MessageCircle className='inline'/> 08023775062</p>
  </footer>
</div>

); }
