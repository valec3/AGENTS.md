# Zod Component Template

import { z } from 'zod'

const UserSchema = z.object({ name: z.string(), email: z.string().email() })
