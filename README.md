// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String    @id @default(cuid())
  name          String?
  email         String   @unique
  emailVerified DateTime?
  password      String   // Hashing akan dilakukan di backend
  accounts      Account[]
  sessions      Session[]
  transactions  Transaction[]
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
}

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String? @db.Text
  access_token      String? @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? @db.Text
  session_state     String?
  user              User    @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  identifier String
  token      String   @unique
  expires    DateTime

  @@unique([identifier, token])
}

enum TransactionStatus {
  PENDING
  SUCCESS
  FAILED
}

model Transaction {
  id              String            @id @default(cuid())
  status          TransactionStatus @default(PENDING)
  amount          Int
  productCode     String
  productName     String
  customerNumber  String
  userId          String
  user            User              @relation(fields: [userId], references: [id], onDelete: Cascade)
  createdAt       DateTime          @default(now())
  updatedAt       DateTime          @updatedAt
}
// lib/prisma.ts
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined
}

export const prisma = globalForPrisma.prisma ?? new PrismaClient()

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma
// lib/auth.ts
import NextAuth from 'next-auth'
import Credentials from 'next-auth/providers/credentials'
import Google from 'next-auth/providers/google'
import { prisma } from './prisma'
import bcrypt from 'bcryptjs'

export const { handlers, signIn, signOut, auth } = NextAuth({
  providers: [
    Google({
      clientId: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    }),
    Credentials({
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' }
      },
      authorize: async (credentials) => {
        const user = await prisma.user.findUnique({
          where: { email: credentials.email as string }
        })

        if (user && await bcrypt.compare(credentials.password as string, user.password)) {
          return user
        }
        return null
      }
    })
  ],
  callbacks: {
    session({ session, token }) {
      if (token.sub && session.user) {
        session.user.id = token.sub
      }
      return session
    }
  }
})
// app/api/products/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { getPriceList } from '@/lib/digiflazz'

export async function GET(request: NextRequest) {
  try {
    const { searchParams } = new URL(request.url)
    const number = searchParams.get('number')
    
    if (!number) {
      return NextResponse.json({ error: 'Number is required' }, { status: 400 })
    }

    // Determine category based on number pattern
    let category = 'pulsa'
    if (number.startsWith('08')) category = 'data'
    if (number.startsWith('token')) category = 'pln'
    if (number.includes('game')) category = 'game'

    const products = await getPriceList(category)
    return NextResponse.json(products)
  } catch (error) {
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    )
  }
}
// lib/digiflazz.ts
// Mock functions for development
export async function getPriceList(category: string) {
  // Simulate API delay
  await new Promise(resolve => setTimeout(resolve, 1000))

  const mockProducts = {
    pulsa: [
      { code: 'p5', name: 'Pulsa 5k', price: 6000, description: 'Pulsa 5.000' },
      { code: 'p10', name: 'Pulsa 10k', price: 11000, description: 'Pulsa 10.000' }
    ],
    data: [
      { code: 'd1', name: 'Paket 1GB', price: 15000, description: '1GB 7 hari' },
      { code: 'd2', name: 'Paket 3GB', price: 25000, description: '3GB 30 hari' }
    ],
    pln: [
      { code: 't20', name: 'Token 20k', price: 20000, description: 'Token Listrik 20.000' },
      { code: 't50', name: 'Token 50k', price: 50000, description: 'Token Listrik 50.000' }
    ],
    game: [
      { code: 'g10', name: 'Voucher 10k', price: 10000, description: 'Voucher Game 10.000' },
      { code: 'g20', name: 'Voucher 20k', price: 20000, description: 'Voucher Game 20.000' }
    ]
  }

  return mockProducts[category as keyof typeof mockProducts] || []
}

export async function createOrder(productCode: string, customerNumber: string) {
  // Simulate API call
  await new Promise(resolve => setTimeout(resolve, 1500))
  
  return {
    success: true,
    refId: `ref-${Date.now()}`,
    message: 'Order processed successfully'
  }
}
// app/page.tsx
'use client'
import { useState } from 'react'
import { Tabs, TabsContent, TabsList, TabsTrigger } from '@/components/ui/tabs'
import { Input } from '@/components/ui/input'
import { Button } from '@/components/ui/button'
import ProductList from '@/components/shared/ProductList'

export default function Home() {
  const [number, setNumber] = useState('')
  const [category, setCategory] = useState('pulsa')

  return (
    <main className="container mx-auto px-4">
      {/* Hero Section */}
      <section className="text-center py-20">
        <h1 className="text-4xl font-bold mb-4">DigiPay Web</h1>
        <p className="text-xl text-muted-foreground">
          Beli pulsa, paket data, token listrik, dan voucher game dengan mudah
        </p>
      </section>

      {/* Quick Purchase Form */}
      <section className="max-w-md mx-auto">
        <Tabs defaultValue="pulsa" onValueChange={setCategory}>
          <TabsList className="grid grid-cols-4">
            <TabsTrigger value="pulsa">Pulsa</TabsTrigger>
            <TabsTrigger value="data">Paket Data</TabsTrigger>
            <TabsTrigger value="pln">Listrik PLN</TabsTrigger>
            <TabsTrigger value="game">Voucher Game</TabsTrigger>
          </TabsList>
          
          <TabsContent value={category}>
            <div className="flex space-x-2 mt-4">
              <Input
                placeholder={
                  category === 'pln' ? 'ID Pelanggan' : 'Nomor HP'
                }
                value={number}
                onChange={(e) => setNumber(e.target.value)}
              />
            </div>
          </TabsContent>
        </Tabs>

        {number && (
          <ProductList category={category} number={number} />
        )}
      </section>
    </main>
  )
}
// components/shared/ProductList.tsx
'use client'
import { useEffect, useState } from 'react'
import { Card, CardContent, CardFooter } from '@/components/ui/card'
import { Button } from '@/components/ui/button'

interface Product {
  code: string
  name: string
  price: number
  description: string
}

export default function ProductList({ category, number }: { category: string; number: string }) {
  const [products, setProducts] = useState<Product[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    const fetchProducts = async () => {
      const response = await fetch(`/api/products?number=${number}`)
      const data = await response.json()
      setProducts(data)
      setLoading(false)
    }

    fetchProducts()
  }, [category, number])

  if (loading) return <div>Loading...</div>

  return (
    <div className="mt-4 space-y-4">
      {products.map((product) => (
        <Card key={product.code}>
          <CardContent>
            <h3 className="font-semibold">{product.name}</h3>
            <p>{product.description}</p>
            <p>Rp {product.price.toLocaleString()}</p>
          </CardContent>
          <CardFooter>
            <Button>Beli Sekarang</Button>
          </CardFooter>
        </Card>
      ))}
    </div>
  )
}
// app/api/order/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { auth } from '@/lib/auth'
import { prisma } from '@/lib/prisma'
import { createOrder } from '@/lib/digiflazz'

export async function POST(request: NextRequest) {
  try {
    const session = await auth()
    if (!session?.user?.id) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
    }

    const { productCode, customerNumber, productName, amount } = await request.json()

    // Create transaction record
    const transaction = await prisma.transaction.create({
      data: {
        productCode,
        productName,
        amount,
        customerNumber,
        userId: session.user.id,
        status: 'PENDING'
      }
    })

    // Simulate payment gateway redirection
    const paymentUrl = simulatePaymentGateway(transaction.id)

    return NextResponse.json({ 
      paymentUrl,
      transactionId: transaction.id 
    })
  } catch (error) {
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    )
  }
}

function simulatePaymentGateway(transactionId: string) {
  return `/payment/simulate?transactionId=${transactionId}`
}
npm install next-auth @prisma/client bcryptjs
npm install -D @types/bcryptjs
DATABASE_URL="postgresql://..."
NEXTAUTH_SECRET="your-secret"
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"
npx prisma generate
npx prisma db push
